# Block 4 Lab — Azure Service Bus, Managed Identity & Polly Resilience (HallRental)

Dec 6, 2026 · Dmytro Baranov

**Status:** `AI-generated · To verify`

## Goal

This lab turns HallRental into a small event-driven system on Azure with no secrets in config, so you can talk about Service Bus, managed identity and resilience patterns from your own hands-on work. It targets the three biggest gaps for an Azure Developer role at an industrial manufacturer: Azure Service Bus, Entra ID / managed identities, and retries, timeouts and circuit breakers.

Time budget: about 14–18 hours, split into 5 evenings (Parts A–D plus a review). Part D's private-endpoint incident is optional.

By the end you should be able to:

- Run HallRental and a worker against Azure SQL, Key Vault, Storage and Service Bus with zero connection strings or keys (managed identity plus Entra RBAC only).
- Publish a `BookingCreated` event from the API and process it in a worker: peek-lock, complete, abandon, dead-letter, and idempotent handling of duplicates.
- Wrap an outbound HTTP call in a Polly v8 pipeline (retry with jitter, per-attempt timeout, circuit breaker), and explain how retries add up across layers.
- Break the system on purpose, find each fault from logs, App Insights and the Service Bus metrics, and fix it. That is the support side you already have, now on a stack you built yourself.
- Explain all of it in English in 2–3 minutes per topic (Interview talking points section).

Use GitHub Copilot or Claude while coding, as the role asks. Then write down in the repo README where the AI was right and where you had to correct it. Interviewers like that story.

## Prerequisites, cost and architecture

The lab builds on the HallRental deployment you already have: App Service, Azure SQL, Key Vault, App Insights, Bicep and GitHub Actions. It adds a Service Bus topic, a Storage account and a .NET Worker Service.

**Tools:** .NET 10 SDK, Azure CLI (`az login` to the same tenant), Bicep CLI, VS Code or Rider, and Copilot or Claude. Optional: Docker, if you take the Container Apps stretch.

**New NuGet packages:**

| Project | Package | Why |
| --- | --- | --- |
| API + Worker | `Azure.Identity` | `DefaultAzureCredential` / `ManagedIdentityCredential` |
| API + Worker | `Microsoft.Extensions.Azure` | `AddAzureClients` registration with a shared credential |
| API + Worker | `Azure.Messaging.ServiceBus` | Sender, processor, dead-letter API |
| API | `Azure.Extensions.AspNetCore.Configuration.Secrets` | Key Vault as a configuration provider |
| Worker | `Azure.Storage.Blobs` | Invoice receipts, idempotency marker |
| Worker | `Microsoft.Extensions.Http.Resilience` | Polly v8 pipelines for `HttpClient` |

**Cost:** Service Bus has to be on the **Standard** tier, because Basic has no topics and no duplicate detection. Standard bills an hourly base fee (around 10 USD a month at the time of writing, so check the pricing page) plus operations. The Storage account costs cents. The optional private endpoint in Part D is billed per hour too. Run the cleanup at the end of each weekend, or keep everything in one resource group (`rg-hallrental-lab4`) and delete it.

**Architecture:** the API saves the booking to Azure SQL and publishes `BookingCreated` to the `booking-events` topic. The `invoicing` subscription feeds the worker. The worker calls a deliberately flaky "partner invoice" endpoint through Polly and writes a receipt blob. Every arrow to an Azure service is authenticated with Entra ID: the App Service's managed identity in Azure, and your own `az login` identity when running locally. Failed messages land in the subscription's dead-letter queue (DLQ).

*[Diagram: Lab 4 architecture · API, Service Bus, worker, 5 Azure services — see the original doc]*

The topic is the only new piece in the path: the API never calls the worker directly, so a slow partner never slows down booking.

## Part A — Managed identity instead of connection strings (3–4 h)

When Part A is done, HallRental's App Service has no secrets in its settings. It reaches Key Vault, Azure SQL, Storage and Service Bus with its system-assigned managed identity, and each service grants only the role it needs.

### A1. Turn on the identity and grant roles

1. Enable the system-assigned identity on the web app. In Bicep, add `identity: { type: 'SystemAssigned' }` to the `Microsoft.Web/sites` resource. To check it by hand: `az webapp identity show -g rg-hallrental-lab4 -n <app>`.
2. Switch Key Vault to the RBAC permission model (`enableRbacAuthorization: true`) if it still uses access policies.
3. Add role assignments in Bicep, scoped to the single resource rather than the resource group:

| Principal | Resource | Built-in role | Role definition ID |
| --- | --- | --- | --- |
| API identity | Key Vault | Key Vault Secrets User | `4633458b-17de-408a-b874-0445c86b69e6` |
| API identity | Service Bus namespace | Azure Service Bus Data Sender | `69a216fc-b8fb-44d8-bc22-1f3c2cd27a39` |
| Worker identity (or your user locally) | Service Bus namespace | Azure Service Bus Data Receiver | `4f6d3b9b-027b-4f4c-9142-0e5a2a2247e0` |
| Worker identity (or your user locally) | Storage account | Storage Blob Data Contributor | `ba92f5b4-2d11-453d-a403-e96b0029c9fe` |

Check the IDs once with `az role definition list --name "Azure Service Bus Data Sender" --query [].name`. Hard-coding IDs is normal in Bicep, but you should know where they come from.

```bicep
resource sbSender 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(sbNamespace.id, webApp.id, 'sb-sender')
  scope: sbNamespace
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '69a216fc-b8fb-44d8-bc22-1f3c2cd27a39')
    principalId: webApp.identity.principalId
    principalType: 'ServicePrincipal'
  }
}
```

For local runs, give your own user the same roles (`principalType: 'User'`, or `az role assignment create --assignee <your-upn> ...`). New role assignments can take several minutes to apply. A 403 straight after deployment is often just that.

### A2. Azure SQL without a password

1. Set an Entra admin on the SQL server (yourself) and keep SQL authentication only until the switch works.
2. Connect as the Entra admin and create a contained user for the app's identity. The name is the web app name:

```sql
CREATE USER [app-hallrental-lab4] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [app-hallrental-lab4];
ALTER ROLE db_datawriter ADD MEMBER [app-hallrental-lab4];
-- EF migrations run from the pipeline under another identity, so no db_owner here
```

3. Change the connection string to `Server=tcp:<server>.database.windows.net;Database=hallrental;Authentication=Active Directory Default;Encrypt=True;`. `Microsoft.Data.SqlClient` gets the token itself.
4. Once it works, turn on "Microsoft Entra authentication only" on the server. That is the moment SQL passwords stop existing.

### A3. Code: one credential, all clients

```csharp
// Program.cs (API)
TokenCredential credential = builder.Environment.IsDevelopment()
    ? new DefaultAzureCredential()          // az login / VS / env vars
    : new ManagedIdentityCredential(ManagedIdentityId.SystemAssigned); // no guessing in prod

builder.Configuration.AddAzureKeyVault(
    new Uri(builder.Configuration["KeyVault:Uri"]!), credential);

builder.Services.AddAzureClients(clients =>
{
    clients.AddServiceBusClientWithNamespace(
        builder.Configuration["ServiceBus:Namespace"]); // "sb-hallrental-lab4.servicebus.windows.net"
    clients.UseCredential(credential);
});
```

Why not `DefaultAzureCredential` everywhere? It walks a chain of credential sources (environment, workload identity, managed identity, Visual Studio, Azure CLI and others). In production that hides misconfiguration and adds latency on failures. Be ready to explain this trade-off in an interview.

### A4. Remove the keys

- Delete every connection string and secret from App Service settings and `appsettings.*.json`. Only URIs and namespace names stay.
- Disable SAS on Service Bus: `az servicebus namespace update -g rg-hallrental-lab4 -n sb-hallrental-lab4 --disable-local-auth true`. Do the same for Storage (`allowSharedKeyAccess: false`).
- **Check:** the app still works, and `az webapp config appsettings list` shows nothing secret. Take a screenshot for the README.

## Part B — Event-driven integration with Service Bus (4–5 h)

When Part B is done, creating a booking publishes one `BookingCreated` event. A separate worker processes it at least once, and a duplicate or a poison message does no harm.

### B1. Infrastructure (Bicep)

- Namespace `sb-hallrental-lab4`, SKU `Standard`, `disableLocalAuth: true`.
- Topic `booking-events`: `requiresDuplicateDetection: true`, `duplicateDetectionHistoryTimeWindow: 'PT10M'`.
- Subscription `invoicing`: `maxDeliveryCount: 5`, `lockDuration: 'PT1M'`, `deadLetteringOnMessageExpiration: true`.
- Optional second subscription `audit` with a SQL filter `eventType = 'BookingCancelled'`. This shows why topics exist: one event, several independent consumers.

### B2. Publisher in the API

```csharp
public record BookingCreated(Guid BookingId, int HallId, DateTimeOffset Start, DateTimeOffset End, decimal Total);

// after SaveChangesAsync succeeded
var evt = new BookingCreated(booking.Id, booking.HallId, booking.Start, booking.End, booking.Total);
var msg = new ServiceBusMessage(BinaryData.FromObjectAsJson(evt))
{
    MessageId     = booking.Id.ToString(),           // duplicate detection key
    CorrelationId = Activity.Current?.TraceId.ToString(),
    ContentType   = "application/json",
    Subject       = nameof(BookingCreated)
};
msg.ApplicationProperties["eventType"] = nameof(BookingCreated);
await _sender.SendMessageAsync(msg, ct);
```

Register the sender once (`ServiceBusSender` is thread-safe and meant to be reused). Never create a client per request.

**The dual-write problem:** if SQL commits and the send fails, the event is lost. If you send first and SQL fails, you get a phantom event. Write it down as a known limitation first. Then, as a stretch, fix it with a transactional outbox: an `OutboxMessages` table written in the same EF transaction, plus a `BackgroundService` that sends and marks rows. This comes up in almost every interview about messaging.

### B3. Worker Service

`dotnet new worker -n HallRental.InvoicingWorker`. Use the same credential setup as in A3.

```csharp
var processor = client.CreateProcessor("booking-events", "invoicing", new ServiceBusProcessorOptions
{
    AutoCompleteMessages = false,          // we decide
    MaxConcurrentCalls   = 4,
    PrefetchCount        = 0,
    MaxAutoLockRenewalDuration = TimeSpan.FromMinutes(5)
});

processor.ProcessMessageAsync += async args =>
{
    BookingCreated? evt;
    try { evt = args.Message.Body.ToObjectFromJson<BookingCreated>(); }
    catch (JsonException ex)
    {   // poison: retrying will never help
        await args.DeadLetterMessageAsync(args.Message, "InvalidPayload", ex.Message);
        return;
    }

    await _invoicing.HandleAsync(evt!, args.CancellationToken); // throws on transient failure
    await args.CompleteMessageAsync(args.Message);
};

processor.ProcessErrorAsync += args =>
{
    _log.LogError(args.Exception, "SB error {Source} {Entity}", args.ErrorSource, args.EntityPath);
    return Task.CompletedTask;
};
```

If the handler throws, the processor abandons the message. Service Bus redelivers it and increments `DeliveryCount`. After `maxDeliveryCount` (5) it goes to the DLQ with reason `MaxDeliveryCountExceeded`.

### B4. Idempotent handler

Delivery is at-least-once, so the same booking can arrive twice. For example, the lock expires while the partner call hangs. Make the side effect safe to repeat:

```csharp
var blob = _container.GetBlobClient($"receipts/{evt.BookingId}.json");
try
{
    await blob.UploadAsync(BinaryData.FromObjectAsJson(receipt),
        new BlobUploadOptions { Conditions = new BlobRequestConditions { IfNoneMatch = ETag.All } }, ct);
}
catch (RequestFailedException ex) when (ex.Status == 409)
{
    _log.LogInformation("Receipt for {BookingId} already exists, skipping", evt.BookingId);
}
```

Pass `Idempotency-Key: {BookingId}` to the partner call as well (Part C), so the partner can deduplicate on its side.

### B5. Watch it work

- Portal: Service Bus namespace → topic → subscription → **Service Bus Explorer**. Peek active messages and the dead-letter queue, then resubmit from the DLQ.
- CLI: `az servicebus topic subscription show -g rg-hallrental-lab4 --namespace-name sb-hallrental-lab4 --topic-name booking-events -n invoicing --query countDetails`.
- Metrics: Active Messages, Dead-lettered Messages, Server Errors, Throttled Requests. Pin them to an Azure dashboard. You'll need them in Part D.
- **Check:** create 20 bookings in a loop. All 20 receipts exist, the DLQ is empty, and sending the same `MessageId` twice within 10 minutes delivers only one message.

## Part C — Polly resilience on the outbound call (3–4 h)

When Part C is done, the worker survives a slow or failing partner. It retries transient errors with backoff and jitter, gives up on each attempt after a fixed timeout, and stops calling a partner that is clearly down (circuit breaker). You can show each behaviour in logs.

### C1. A partner that misbehaves on demand

Add a fake endpoint to HallRental, or to a tiny separate minimal API, controlled by configuration so you can change behaviour without redeploying code:

```csharp
app.MapPost("/partner/invoices", async (InvoiceRequest req, IOptionsMonitor<ChaosOptions> chaos, HttpContext ctx) =>
{
    var c = chaos.CurrentValue;                       // FailureRate 0..1, DelayMs, Return429
    if (c.DelayMs > 0) await Task.Delay(c.DelayMs);
    if (c.Return429) { ctx.Response.Headers.RetryAfter = "5"; return Results.StatusCode(429); }
    if (Random.Shared.NextDouble() < c.FailureRate) return Results.StatusCode(503);
    return Results.Ok(new { invoiceId = Guid.NewGuid(), req.BookingId });
});
```

Toggle it with App Service settings (`Chaos__FailureRate=0.5`) or locally in `appsettings.Development.json`.

### C2. Standard pipeline first

```csharp
builder.Services.AddHttpClient<PartnerInvoiceClient>(c => c.BaseAddress = new(cfg["Partner:BaseUrl"]!))
    .AddStandardResilienceHandler(o =>
    {
        o.Retry.MaxRetryAttempts            = 3;
        o.Retry.UseJitter                   = true;
        o.AttemptTimeout.Timeout            = TimeSpan.FromSeconds(2);
        o.TotalRequestTimeout.Timeout       = TimeSpan.FromSeconds(15);
        o.CircuitBreaker.SamplingDuration   = TimeSpan.FromSeconds(30);
        o.CircuitBreaker.MinimumThroughput  = 5;     // default is high, lowered to see it trip in the lab
        o.CircuitBreaker.FailureRatio       = 0.5;
        o.CircuitBreaker.BreakDuration      = TimeSpan.FromSeconds(20);
    });
```

The standard handler chains, from outer to inner: rate limiter → total timeout → retry → circuit breaker → per-attempt timeout. It retries on `HttpRequestException`, 408, 429, 5xx and attempt timeouts, and honours `Retry-After`. Options are validated at startup (for example, the sampling duration has to be at least twice the attempt timeout), so a bad combination fails fast. Read that error once on purpose.

### C3. Then build the same pipeline by hand

Replace the standard handler with `AddResilienceHandler("partner", b => ...)`: `AddTimeout` (total), `AddRetry(new HttpRetryStrategyOptions { ... })`, `AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions { ... })`, `AddTimeout` (per attempt). Add `OnRetry` and `OnOpened` / `OnClosed` callbacks that log the attempt number, delay and outcome. Writing it once by hand is what lets you answer "why is the attempt timeout inside the retry?" without hesitating.

### C4. Make retries and the message pipeline agree

- **Retries multiply.** 4 HTTP attempts (1 + 3 retries) × 5 Service Bus deliveries means up to 20 calls to the partner for one booking. That is why the `Idempotency-Key` header and the receipt check from B4 matter.
- **Don't retry what can't succeed.** A 400 or validation error goes straight to dead-letter. Only transient errors are thrown back to Service Bus.
- **Circuit open = back off as a whole.** When the call throws `BrokenCircuitException`, abandon the message (or stop the processor briefly) instead of burning delivery attempts in a tight loop.
- **Keep the total time under the lock.** The total HTTP timeout (15 s) has to stay well below `lockDuration` (1 min), or auto-renew has to cover the gap. Otherwise you get `MessageLockLost` and duplicates (incident D4).

### C5. Observe

App Insights picks up the `HttpClient` calls as dependencies. In Logs:

```kusto
dependencies
| where timestamp > ago(30m) and target has "partner"
| summarize calls = count(), failed = countif(success == false), p95 = percentile(duration, 95) by bin(timestamp, 1m), resultCode
| order by timestamp asc
```

**Check:** with `FailureRate=0.3`, all bookings still get receipts and the logs show retries. With `FailureRate=1`, the circuit opens, messages end up in the DLQ after 5 deliveries, and once you set the rate back to 0 and resubmit them from the DLQ, everything completes.

## Part D — Break-and-fix incidents (3–4 h)

Each incident is injected on purpose and then diagnosed the way you would in production: symptom first, evidence second, fix last. For each one, write a 5-line RCA in the repo (`docs/incidents/D1.md` and so on): symptom, evidence, root cause, fix, prevention. These RCAs are your best interview material, because they join your 17 years of troubleshooting with a stack you built.

| # | Inject | Symptom you should see | Where to look | Fix and prevention |
| --- | --- | --- | --- | --- |
| D1 | Remove the worker's *Data Receiver* role | Processor errors `UnauthorizedAccessException`, mentioning the missing `Listen` claim; Active Messages grows | `ProcessErrorAsync` logs, subscription metrics, Activity log for the role deletion | Restore the role in Bicep; alert on Active Messages above a threshold for 10 min |
| D2 | Run locally while logged in to another tenant (or with only a Visual Studio account signed in) | Key Vault `403 ForbiddenByRbac`, or `CredentialUnavailableException` listing every source in the chain | The exception text (it lists each credential it tried), `az account show` | Set `AZURE_TENANT_ID`, or use `AzureCliCredential` explicitly in dev |
| D3 | Set `Chaos__FailureRate=1` for 10 min | Dead-lettered Messages climbs; DLQ reason `MaxDeliveryCountExceeded`; circuit open in logs | Service Bus Explorer → DLQ → message properties; KQL from C5 | Fix the partner, resubmit from the DLQ; alert on DLQ count > 0 |
| D4 | `Chaos__DelayMs=70000`, auto lock renewal off | `MessageLockLostException`, the same booking processed twice; idempotency log line "already exists" | Worker logs with `DeliveryCount`, blob receipts | Total HTTP timeout below `lockDuration`; keep `MaxAutoLockRenewalDuration`; idempotent handler |
| D5 | Drop the SQL contained user for the app | API 500s; `Login failed for user '<token-identified principal>'` | App Insights exceptions, SQL audit log | Recreate the user in the migration or deployment script, not by hand |
| D6 | Send a message with broken JSON (Service Bus Explorer → Send) | Goes straight to DLQ with reason `InvalidPayload`, no retries | DLQ properties `DeadLetterReason` / `DeadLetterErrorDescription` | Contract tests for the event schema; version the event (`BookingCreated.v2`) instead of changing it in place |
| D7 (stretch) | Storage: disable public network access, add a private endpoint, but no VNet integration on App Service | Worker in Azure gets `403 AuthorizationFailure` from Blob Storage; locally it fails too | `nslookup <account>.blob.core.windows.net` from the Kudu console (public vs `privatelink` IP), Storage diagnostics | App Service regional VNet integration + private DNS zone `privatelink.blob.core.windows.net` linked to the VNet |

D7 covers the networking line of the job description: App Service networking, private endpoints and firewall rules. It costs a little more and takes about an hour, so do it last. If time allows, add the same for Service Bus (a private endpoint needs the Premium tier, so just restrict with IP firewall rules on Standard and note the difference).

## Interview talking points

Rehearse each answer out loud in English, about 60–90 seconds, and record yourself once. Every answer should end with "in my lab, I saw ..." plus a concrete detail from Part D.

**Questions to rehearse:**

1. Queue vs topic: when do you need subscriptions and filters?
2. Peek-lock vs receive-and-delete. What happens when the lock expires?
3. What does "at-least-once" mean for your code? How did you make the handler idempotent?
4. What is the dead-letter queue? Name two reasons a message lands there and how you reprocess it.
5. How do you keep ordering per booking? (Sessions with `SessionId = BookingId`. Name the trade-off: concurrency per session.)
6. The dual-write problem and the transactional outbox.
7. System-assigned vs user-assigned managed identity: when would you choose the second? (Shared by several apps, survives redeploy, pre-granted before the app exists.)
8. What does `DefaultAzureCredential` do, and why would you avoid it in production?
9. How does an app authenticate to Azure SQL without a password, step by step?
10. Retry vs circuit breaker vs timeout: what does each protect against? Why jitter?
11. Per-attempt timeout vs total timeout: which one goes inside the retry and why?
12. Retries across layers multiply. Give the numbers from your lab and explain how you limited the damage.
13. Private endpoint vs service endpoint vs IP firewall rules. What changes in DNS with a private endpoint?

**Your bridge story (1 minute):** at Sitecore you handled many incidents where xDB contacts with an excessive number of interactions caused high CPU on a collection shard and broke the whole system. Use it to explain why you care about backpressure, poison messages and circuit breakers: you have seen what a single bad record does to a distributed system in production. Then say that this lab is where you built those protections yourself.

**How to put it on the CV once done** (only after the checklist is complete): "Built an event-driven extension of a .NET 10 API on Azure: Service Bus topics/subscriptions with DLQ handling and idempotent consumers, passwordless access via managed identity and Entra RBAC (Azure SQL, Key Vault, Storage), Polly v8 resilience pipelines, infrastructure in Bicep, CI/CD in GitHub Actions."

## TODO checklist

Tick items as you go. A ticked item means its **Check** step passed, not just that the code was written.

**Evening 1: Part A**

- [ ] Resource group `rg-hallrental-lab4` and the Bicep changes for identity, Key Vault RBAC and role assignments deployed through GitHub Actions
- [ ] Same roles granted to your own user for local runs
- [ ] Azure SQL: Entra admin set, contained user for the app created, connection string switched to `Active Directory Default`
- [ ] `ManagedIdentityCredential` in prod and `DefaultAzureCredential` in dev wired through `AddAzureClients`
- [ ] All secrets removed; Service Bus local auth and Storage shared keys disabled; README screenshot of clean app settings

**Evening 2: Part B**

- [ ] Service Bus namespace (Standard), topic `booking-events` with duplicate detection, subscription `invoicing` in Bicep
- [ ] Publisher in the API with `MessageId = BookingId`
- [ ] Worker Service with a manual-complete processor, dead-lettering for invalid payloads
- [ ] Idempotent receipt write (`IfNoneMatch = ETag.All`)
- [ ] Check passed: 20 bookings → 20 receipts, empty DLQ, duplicate send delivered once

**Evening 3: Part C**

- [ ] Chaos partner endpoint with `FailureRate`, `DelayMs`, `Return429`
- [ ] Standard resilience handler configured, then rebuilt by hand with logging callbacks
- [ ] `BrokenCircuitException` handled by abandoning, not tight-looping
- [ ] KQL query saved in App Insights; check passed at `FailureRate` 0.3 and 1

**Evening 4: Part D**

- [ ] D1–D6 injected, diagnosed and fixed, with an RCA file each
- [ ] Alerts: Active Messages above threshold, DLQ count > 0
- [ ] D7 private endpoint + VNet integration (stretch)

**Evening 5: wrap-up**

- [ ] Stretch: transactional outbox
- [ ] Stretch: worker in Azure Container Apps with a user-assigned identity
- [ ] README with the architecture, how to run it, and the AI-assistance notes; pushed to `dmytrobaranov-labs`
- [ ] All 13 interview questions rehearsed out loud, one answer recorded
- [ ] CV line added; resources deleted

## Cleanup

Everything lives in one resource group, so one command removes it:

```bash
az group delete -n rg-hallrental-lab4 --yes --no-wait
```

If you added the lab resources to HallRental's existing resource group, delete the Service Bus namespace, the lab Storage account and any private endpoint one by one instead. Then remove the role assignments for your own user (`az role assignment list --assignee <your-upn> --all -o table`).
