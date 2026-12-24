# ADR-007: Модель доменных событий и схема топиков Kafka

- **Статус:** Accepted
- **Дата:** 2026-12-18
- **Автор:** Архитектурный комитет GoFuture
- **Связанные ADR:** ADR-002, ADR-008, ADR-009, ADR-010
- **Связанные артефакты:** [c2-event-platform.puml](../diagrams/c2-event-platform.puml)

## Контекст

Для обработки 500k конкурентных поездок и динамического ценообразования требуется событийная платформа с доменными событиями. Региональная изоляция данных (ЮВА, Южная Америка) и мультитенантность (`tenant_id`) должны быть заложены в модель событий. Монолит уже использует RabbitMQ для Celery-задач, но для потоковой обработки требуется Kafka.

## Требования

- Модель доменных событий: BookingCreated, DriverLocationUpdated, PaymentAuthorized, RideCompleted и др.
- Схема топиков Kafka с партиционированием по регионам.
- Совместимость с мультитенантностью (`tenant_id`) и региональной изоляцией (`region_id`).
- Эволюция схем событий без простоя.

## Решение

### Доменные события

| Событие | Продюсер | Ключевые поля | Потребители |
|---|---|---|---|
| `BookingCreated` | Booking Service | `booking_id`, `passenger_id`, `tenant_id`, `region_id`, `pickup`, `dropoff`, `timestamp` | Pricing, Geography, Fraud, Analytics, Notification |
| `BookingCancelled` | Booking Service | `booking_id`, `reason`, `cancelled_by`, `timestamp` | Driver, Payments, Notification, Analytics |
| `DriverLocationUpdated` | Driver Service | `driver_id`, `lat`, `lon`, `region_id`, `timestamp` | Geography, Analytics |
| `DriverAssigned` | Booking Service | `booking_id`, `driver_id`, `eta`, `timestamp` | Notification, Analytics |
| `RideStarted` | Booking Service | `booking_id`, `driver_id`, `start_time` | Payments, Analytics |
| `RideCompleted` | Booking Service | `booking_id`, `driver_id`, `distance`, `duration`, `timestamp` | Payments, Pricing, Analytics, Notification |
| `PaymentAuthorized` | Payments Service | `payment_id`, `booking_id`, `amount`, `currency`, `tenant_id`, `region_id` | Booking, Notification, Analytics |
| `PaymentFailed` | Payments Service | `payment_id`, `booking_id`, `reason`, `timestamp` | Booking, Notification, Fraud |
| `PayoutInitiated` | Driver Service | `payout_id`, `driver_id`, `amount`, `timestamp` | Payments, Analytics |
| `FraudCheckCompleted` | Fraud Service | `check_id`, `booking_id`, `score`, `decision`, `timestamp` | Booking, Payments |
| `SurgeUpdated` | Pricing Service | `region_id`, `zone_id`, `multiplier`, `timestamp` | Booking, Geography, Analytics |
| `DriverRebalanced` | Geography Service | `region_id`, `zone_id`, `recommended_drivers`, `timestamp` | Driver, Analytics |

### Схема топиков Kafka

**Принцип партиционирования:** ключ партиции = `region_id` (или `tenant_id:region_id` для мультитенантных топиков). Это обеспечивает:
- Локальность обработки: все события региона попадают в одну партицию (или набор партиций) — consumer может обрабатывать регион локально.
- Изоляция: данные региона не покидают регион (регуляторика).
- Масштабирование: количество партиций = количество регионов × фактор параллелизма (например, 3 региона × 10 = 30 партиций).

| Топик | Партиции | Ключ | Retention | Compaction | Назначение |
|---|---|---|---|---|---|
| `goFuture.booking.events` | 30 (3 региона × 10) | `region_id` | 7 дней | Нет | BookingCreated, BookingCancelled, DriverAssigned, RideStarted, RideCompleted |
| `goFuture.driver.location` | 30 | `region_id` | 24 часа | Нет | DriverLocationUpdated (high-frequency) |
| `goFuture.payment.events` | 30 | `region_id` | 30 дней | Нет | PaymentAuthorized, PaymentFailed |
| `goFuture.pricing.events` | 15 (3 × 5) | `region_id` | 7 дней | Нет | SurgeUpdated |
| `goFuture.fraud.events` | 15 | `region_id` | 30 дней | Нет | FraudCheckCompleted |
| `goFuture.notification.commands` | 15 | `region_id` | 3 дня | Нет | Команды на отправку уведомлений |
| `goFuture.analytics.events` | 30 | `region_id` | 30 дней | Нет | Все события для аналитики (fan-out) |
| `goFuture.saga.state` | 30 | `booking_id` | 30 дней | **Да** | Состояние Saga (compacted topic) |
| `goFuture.dlq` | 3 (по одному на регион) | `region_id` | 30 дней | Нет | Dead Letter Queue |

**Мультитенантность:** в топиках, где требуется изоляция тенантов (например, `booking.events`), ключ может быть `tenant_id:region_id`. Это гарантирует, что события одного тенанта обрабатываются последовательно, а разные тенанты не блокируют друг друга.

### Эволюция схем

- **Schema Registry (Confluent/Apicurio):** все события регистрируются с Avro/Protobuf-схемой.
- **Backward-compatible изменения:** добавление опциональных полей — безопасно; удаление полей — только через новую версию события (`BookingCreatedV2`).
- **Consumer-driven contracts:** потребители регистрируют ожидания; CI/CD блокирует breaking changes.

## Альтернативы

- RabbitMQ для всех событий — отклонено: не поддерживает партиционирование по регионам и retention для replay.
- Единый топик для всех событий — отклонено: невозможно независимо масштабировать потребителей и управлять retention.
- Партиционирование по `booking_id` — отклонено: не обеспечивает региональную локальность и изоляцию.

## Компромиссы и риски

- `DriverLocationUpdated` — high-frequency (сотни тысяч событий/сек). Retention 24 часа и партиционирование по региону снижают нагрузку на хранилище, но требуют агрегации в Flink для аналитики.
- Compaction на `saga.state` требует ключей с одинаковым `booking_id` — это гарантирует последнее состояние Saga.
- Schema Registry — дополнительная инфраструктура, но без неё эволюция схем невозможна безопасно.
- Риск: перекос партиций при неравномерной нагрузке регионов — митигация: мониторинг lag по партициям, ребалансировка.

## Последствия

- Все доменные события публикуются в Kafka с ключом `region_id`.
- Schema Registry — обязательный компонент платформы.
- Потребители обязаны использовать `read_committed` для exactly-once.
