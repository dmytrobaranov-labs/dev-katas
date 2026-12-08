# Block 7 Lab — MQTT microservices on .NET 8 (logistics)

Dec 8, 2026 · Dmytro Baranov

**Status:** `AI-generated · To verify`

Лаба на \~16 ч закрывает главные пробелы под вакансию Middle .NET Engineer в логистической компании: MQTT, микросервисы и T-SQL-оптимизацию. На выходе — репозиторий в dmytrobaranov-labs: мини-система трекинга отправок в docker-compose, которую можно показать и о которой можно рассказать на интервью.

## Архитектура

*[Diagram: архитектура лабы · 5 компонентов — see the original doc]*

Трекеры и API не знают друг о друге: всё идёт через брокер. Processor запущен в двух экземплярах и делит поток сообщений, API читает из SQL и отправляет команды трекерам обратно через MQTT.

## Этапы

Всего \~16 ч, 6 этапов. Каждый этап заканчивается коммитом и рабочим `docker compose up`. Код можно генерировать с Claude Code, но каждую строку нужно понимать: на интервью спросят «почему так».

| Этап | Что делаем | Часы |
| --- | --- | --- |
| 1 | Теория MQTT + Mosquitto руками | 2 |
| 2 | Tracker Simulator — публикация на MQTTnet | 2 |
| 3 | Status Processor — подписка, запись в SQL Server | 3.5 |
| 4 | Shipment API — ASP.NET Core, команды через MQTT | 3 |
| 5 | T-SQL: объём данных, планы, индексы | 3.5 |
| 6 | Инциденты, README, публикация | 2 |

### 1. Теория MQTT + Mosquitto руками (2 ч)

- [ ] Разобраться: broker, client id, topics и wildcards `+` / `#`, QoS 0/1/2, retained message, Last Will (LWT), clean vs persistent session, keep-alive
- [ ] Поднять `eclipse-mosquitto:2` в Docker, подписаться `mosquitto_sub -t 'fleet/#' -v`, публиковать `mosquitto_pub`
- [ ] Проверить руками: retained-сообщение получает новый подписчик; LWT срабатывает при `kill` клиента; QoS 1 даёт дубли после переподключения
- [ ] Записать в README своими словами: чем MQTT отличается от Kafka/Service Bus (лёгкий pub/sub для устройств, нет хранения истории, брокер не очередь)

### 2. Tracker Simulator (2 ч)

- [ ] Worker Service .NET 8 + пакет `MQTTnet`; N трекеров (по одному клиенту на трекер, client id = trackerId)
- [ ] Публикация каждые 2–5 с в `fleet/{trackerId}/telemetry`: JSON `{ messageId, shipmentId, lat, lon, temperature, ts }`, QoS 1
- [ ] Статус в `fleet/{trackerId}/status` (`online`) с retain; LWT = `offline` с retain
- [ ] Подписка на команды `fleet/{trackerId}/cmd` (например, сменить интервал отправки)
- [ ] Автопереподключение с backoff; конфиг через `appsettings.json` / env

### 3. Status Processor (3.5 ч)

- [ ] Worker Service: shared subscription `$share/processors/fleet/+/telemetry` (MQTT 5) — два экземпляра делят нагрузку
- [ ] Схема БД (EF Core migrations или чистый SQL): `Shipments`, `TrackingEvents (Id, MessageId, ShipmentId, Lat, Lon, Temperature, EventTime)`, `TrackerStatus`
- [ ] Идемпотентность: уникальный индекс на `MessageId`, дубль QoS 1 игнорируется без ошибки
- [ ] Обработка статусов `online/offline` → `TrackerStatus`
- [ ] Правило: температура вне диапазона → событие `ShipmentAlert` в `alerts/{shipmentId}`
- [ ] Логи через `ILogger` + structured logging (Serilog в консоль), correlation по `messageId`

### 4. Shipment API (3 ч)

- [ ] ASP.NET Core Web API (контроллеры, не minimal API — в вакансии MVC): `GET /shipments/{id}`, `GET /shipments/{id}/track?from=&to=`, `POST /shipments`, `POST /trackers/{id}/commands`
- [ ] Отправка команды через MQTT из API (hosted MQTT client как singleton, DI)
- [ ] Валидация, ProblemDetails, Swagger
- [ ] Пара xUnit-тестов: unit на правило температуры, integration на API (WebApplicationFactory)
- [ ] Health checks: `/health` проверяет SQL и подключение к брокеру

### 5. T-SQL: объём данных, планы, индексы (3.5 ч)

- [ ] Залить 2–5 млн строк в `TrackingEvents` (скрипт генерации на T-SQL или bulk insert)
- [ ] Запрос трека за период: снять Actual Execution Plan, `SET STATISTICS IO, TIME ON` — до и после индекса `(ShipmentId, EventTime) INCLUDE (Lat, Lon, Temperature)`
- [ ] Сравнить sargable vs non-sargable: `WHERE CAST(EventTime AS date) = ...` против диапазона дат
- [ ] Запрос «последняя позиция по каждой отправке»: `ROW_NUMBER()` vs `CROSS APPLY TOP 1` — сравнить планы
- [ ] Посмотреть parameter sniffing на хранимой процедуре (одна отправка с 1 млн событий, остальные по 100) и `OPTION (RECOMPILE)`
- [ ] Записать цифры (logical reads, время) в README — это готовая история для интервью

### 6. Инциденты, README, публикация (2 ч)

- [ ] Прогнать 2–3 инцидента из следующего раздела, записать симптом → диагностика → причина → фикс
- [ ] README: схема, как запустить, решения и компромиссы (QoS, идемпотентность, индексы)
- [ ] Опубликовать в GitHub dmytrobaranov-labs и добавить строку в CV

## Инциденты для отладки

Каждый инцидент — 20–40 минут. Лучше, если поломку внесёт Claude, не говоря, что именно сломано: так это похоже на реальную смену.

| Инцидент | Как сломать | Симптом | Где искать |
| --- | --- | --- | --- |
| Дубли в треке | Убрать уникальный индекс на `MessageId`, перезапускать брокер под нагрузкой | В `TrackingEvents` повторяются точки | Логи processor по `messageId`, QoS 1 + переподключение |
| Трекеры «пропали» | Дать двум трекерам одинаковый client id | Трекеры по очереди уходят в `offline`, LWT срабатывает без причины | Логи Mosquitto: `already connected, closing old connection` |
| Сообщения не доходят | Опечатка в фильтре подписки (`fleet/telemetry/+`) | Processor работает, в БД пусто | `mosquitto_sub -t '#' -v`, сравнить topic и filter |
| Растёт задержка | Синхронный `SaveChanges` на каждое сообщение + медленный запрос в обработчике | Отставание событий растёт, CPU SQL высокий | `EventTime` vs время записи, план запроса, батчинг |
| Медленный API трека | Удалить индекс `(ShipmentId, EventTime)` | `GET /track` отвечает секунды | `STATISTICS IO`, Clustered Index Scan в плане |
| Нет переподключения | Убрать reconnect-логику, перезапустить брокер | После рестарта брокера данные не идут | Логи клиента: `Disconnected`, health check |

Для каждого инцидента записать в `incidents/NN.md`: симптом → что проверил → причина → фикс → как не допустить повторения.

## Что рассказать на собеседовании

Одна история на 2 минуты по-английски: «I built a small shipment-tracking system: trackers publish telemetry over MQTT to Mosquitto, two processor instances share the subscription and write to SQL Server idempotently, and an ASP.NET Core API serves tracks and sends commands back to devices over MQTT. Then I tuned the track query on 5 million rows — logical reads went from X to Y with a covering index». Цифры X и Y взять из этапа 5.

### Вопросы для самопроверки

- [ ] Чем отличаются QoS 0, 1 и 2? Почему QoS 1 даёт дубли и как с ними жить?
- [ ] Что такое retained message и Last Will? Как с их помощью показывать статус устройства?
- [ ] Clean session vs persistent session: что происходит с сообщениями, пока клиент офлайн?
- [ ] Как масштабировать подписчиков (shared subscriptions)? Что с порядком сообщений?
- [ ] MQTT vs Kafka vs Azure Service Bus: когда что выбрать?
- [ ] Что такое идемпотентный обработчик? Где хранить ключ дедупликации?
- [ ] Outbox pattern: какую проблему решает между БД и брокером?
- [ ] Как связать логи нескольких сервисов в одну цепочку (correlation id)?
- [ ] Clustered vs nonclustered index, covering index, INCLUDE — когда что?
- [ ] Что такое sargability? Пример non-sargable условия.
- [ ] Parameter sniffing: симптом и способы лечения.
- [ ] Чем отличается .NET Framework 4.x от .NET 8 и как переносить код (что ломается: System.Web, конфиг, DI)?
- [ ] Singleton MQTT-клиент в DI: почему не scoped? Как сделать graceful shutdown?
- [ ] Как ты используешь AI-инструменты в разработке и где им не доверяешь?
