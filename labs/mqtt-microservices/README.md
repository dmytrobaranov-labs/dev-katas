# Block 7 Lab — MQTT microservices on .NET 8 (logistics)

Dec 8, 2026 · Dmytro Baranov

**Status:** `AI-generated · To verify`

This \~16-hour lab closes the main gaps for a Middle .NET Engineer role at a logistics company: MQTT, microservices and T-SQL tuning. The outcome is a repository in dmytrobaranov-labs: a small shipment-tracking system in docker-compose that you can demo and talk about in an interview.

## Architecture

*[Diagram: lab architecture · 5 components — see the original doc]*

Trackers and the API don't know about each other: everything goes through the broker. The processor runs as two instances that share the message stream; the API reads from SQL and sends commands back to trackers over MQTT.

## Stages

About 16 hours in 6 stages. Each stage ends with a commit and a working `docker compose up`. You can generate code with Claude Code, but you need to understand every line: the interview will ask "why this way".

| Stage | What we do | Hours |
| --- | --- | --- |
| 1 | MQTT theory + Mosquitto hands-on | 2 |
| 2 | Tracker Simulator — publishing with MQTTnet | 2 |
| 3 | Status Processor — subscription, writing to SQL Server | 3.5 |
| 4 | Shipment API — ASP.NET Core, commands over MQTT | 3 |
| 5 | T-SQL: data volume, plans, indexes | 3.5 |
| 6 | Incidents, README, publishing | 2 |

### 1. MQTT theory + Mosquitto hands-on (2 h)

- [ ] Learn: broker, client id, topics and wildcards `+` / `#`, QoS 0/1/2, retained message, Last Will (LWT), clean vs persistent session, keep-alive
- [ ] Run `eclipse-mosquitto:2` in Docker, subscribe with `mosquitto_sub -t 'fleet/#' -v`, publish with `mosquitto_pub`
- [ ] Check by hand: a new subscriber receives the retained message; LWT fires when you `kill` the client; QoS 1 produces duplicates after a reconnect
- [ ] Write in the README in your own words how MQTT differs from Kafka/Service Bus (lightweight pub/sub for devices, no history storage, the broker is not a queue)

### 2. Tracker Simulator (2 h)

- [ ] .NET 8 Worker Service + the `MQTTnet` package; N trackers (one client per tracker, client id = trackerId)
- [ ] Publish every 2–5 s to `fleet/{trackerId}/telemetry`: JSON `{ messageId, shipmentId, lat, lon, temperature, ts }`, QoS 1
- [ ] Status in `fleet/{trackerId}/status` (`online`) with retain; LWT = `offline` with retain
- [ ] Subscribe to commands on `fleet/{trackerId}/cmd` (for example, change the send interval)
- [ ] Auto-reconnect with backoff; configuration via `appsettings.json` / env

### 3. Status Processor (3.5 h)

- [ ] Worker Service: shared subscription `$share/processors/fleet/+/telemetry` (MQTT 5) — two instances share the load
- [ ] Database schema (EF Core migrations or plain SQL): `Shipments`, `TrackingEvents (Id, MessageId, ShipmentId, Lat, Lon, Temperature, EventTime)`, `TrackerStatus`
- [ ] Idempotency: a unique index on `MessageId`; a QoS 1 duplicate is ignored without an error
- [ ] Handle `online/offline` statuses → `TrackerStatus`
- [ ] Rule: temperature out of range → a `ShipmentAlert` event to `alerts/{shipmentId}`
- [ ] Logging through `ILogger` + structured logging (Serilog to the console), correlation by `messageId`

### 4. Shipment API (3 h)

- [ ] ASP.NET Core Web API (controllers, not minimal API — the role asks for MVC): `GET /shipments/{id}`, `GET /shipments/{id}/track?from=&to=`, `POST /shipments`, `POST /trackers/{id}/commands`
- [ ] Send commands over MQTT from the API (hosted MQTT client as a singleton, DI)
- [ ] Validation, ProblemDetails, Swagger
- [ ] A couple of xUnit tests: a unit test for the temperature rule, an integration test for the API (WebApplicationFactory)
- [ ] Health checks: `/health` checks SQL and the broker connection

### 5. T-SQL: data volume, plans, indexes (3.5 h)

- [ ] Load 2–5 million rows into `TrackingEvents` (a T-SQL generator script or bulk insert)
- [ ] Track-for-a-period query: capture the Actual Execution Plan and `SET STATISTICS IO, TIME ON` before and after the index `(ShipmentId, EventTime) INCLUDE (Lat, Lon, Temperature)`
- [ ] Compare sargable vs non-sargable: `WHERE CAST(EventTime AS date) = ...` against a date range
- [ ] "Latest position per shipment" query: `ROW_NUMBER()` vs `CROSS APPLY TOP 1` — compare the plans
- [ ] Look at parameter sniffing on a stored procedure (one shipment with 1 million events, the rest with 100 each) and `OPTION (RECOMPILE)`
- [ ] Record the numbers (logical reads, time) in the README — a ready-made interview story

### 6. Incidents, README, publishing (2 h)

- [ ] Run 2–3 incidents from the next section and write down symptom → diagnosis → cause → fix
- [ ] README: diagram, how to run it, decisions and trade-offs (QoS, idempotency, indexes)
- [ ] Publish to GitHub dmytrobaranov-labs and add a line to the CV

## Incidents to debug

Each incident takes 20–40 minutes. It is better if Claude introduces the fault without telling you what is broken: that is closer to a real shift.

| Incident | How to break it | Symptom | Where to look |
| --- | --- | --- | --- |
| Duplicates in the track | Remove the unique index on `MessageId`, restart the broker under load | Points repeat in `TrackingEvents` | Processor logs by `messageId`, QoS 1 + reconnect |
| Trackers "disappeared" | Give two trackers the same client id | Trackers take turns going `offline`, LWT fires for no reason | Mosquitto logs: `already connected, closing old connection` |
| Messages don't arrive | Typo in the subscription filter (`fleet/telemetry/+`) | The processor runs, the database is empty | `mosquitto_sub -t '#' -v`, compare topic and filter |
| Growing lag | Synchronous `SaveChanges` per message + a slow query in the handler | Event lag grows, SQL CPU is high | `EventTime` vs write time, query plan, batching |
| Slow track API | Drop the `(ShipmentId, EventTime)` index | `GET /track` takes seconds | `STATISTICS IO`, Clustered Index Scan in the plan |
| No reconnect | Remove the reconnect logic, restart the broker | No data after a broker restart | Client logs: `Disconnected`, health check |

For each incident write `incidents/NN.md`: symptom → what you checked → cause → fix → how to prevent a repeat.

## What to tell in the interview

One 2-minute story in English: "I built a small shipment-tracking system: trackers publish telemetry over MQTT to Mosquitto, two processor instances share the subscription and write to SQL Server idempotently, and an ASP.NET Core API serves tracks and sends commands back to devices over MQTT. Then I tuned the track query on 5 million rows — logical reads went from X to Y with a covering index." Take X and Y from stage 5.

### Self-check questions

- [ ] How do QoS 0, 1 and 2 differ? Why does QoS 1 produce duplicates and how do you live with them?
- [ ] What are a retained message and Last Will? How do you use them to show device status?
- [ ] Clean session vs persistent session: what happens to messages while the client is offline?
- [ ] How do you scale subscribers (shared subscriptions)? What happens to message ordering?
- [ ] MQTT vs Kafka vs Azure Service Bus: when to choose which?
- [ ] What is an idempotent handler? Where do you store the deduplication key?
- [ ] Outbox pattern: what problem does it solve between the database and the broker?
- [ ] How do you link logs from several services into one chain (correlation id)?
- [ ] Clustered vs nonclustered index, covering index, INCLUDE — when to use which?
- [ ] What is sargability? Give an example of a non-sargable condition.
- [ ] Parameter sniffing: the symptom and ways to fix it.
- [ ] How does .NET Framework 4.x differ from .NET 8 and how do you port code (what breaks: System.Web, configuration, DI)?
- [ ] Singleton MQTT client in DI: why not scoped? How do you do a graceful shutdown?
- [ ] How do you use AI tools in development and where don't you trust them?
