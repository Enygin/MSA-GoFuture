# ADR-010: Механизмы надёжной доставки

- **Статус:** Accepted
- **Дата:** 2026-12-18
- **Автор:** Архитектурный комитет GoFuture
- **Связанные ADR:** ADR-007, ADR-008, ADR-009
- **Связанные артефакты:** [c2-event-platform.puml](../diagrams/c2-event-platform.puml)

## Контекст

События Saga и доменные события критичны: потеря `PaymentAuthorized` или `BookingCreated` приводит к рассинхронизации. Kafka по умолчанию гарантирует at-least-once, но для exactly-once требуется cooperation с продюсером и потребителем. Внешние системы (FCM, банки) не поддерживают exactly-once — нужна стратегия компенсации.

## Требования

- Exactly-once для внутренних Kafka-потоков (Saga, доменные события).
- At-least-once для внешних систем с идемпотентными потребителями.
- Dead Letter Queue для необработанных событий.
- Идемпотентность всех продюсеров и потребителей.
- Мониторинг lag и ошибок доставки.

## Решение

### Внутренние Kafka-потоки: exactly-once

**Продюсер:**

~~~properties
acks=all
enable.idempotence=true
max.in.flight.requests.per.connection=5
retries=Integer.MAX_VALUE
~~~

**Потребитель:**

~~~properties
isolation.level=read_committed
enable.auto.commit=false
~~~

**Транзакции Kafka:** продюсер оборачивает запись в `beginTransaction()` / `commitTransaction()`. Потребитель читает только committed-сообщения.

**Kafka Streams:** `processing.guarantee=exactly_once_v2` — встроенная поддержка.

**Flink:** checkpointing с `EXACTLY_ONCE`, транзакционный продюсер.

### Внешние системы: at-least-once + идемпотентность

| Система | Стратегия | Идемпотентность |
|---|---|---|
| FCM/APNS/Huawei | At-least-once, retry с backoff | `notification_id` как ключ дедупликации |
| Банковские API | At-least-once, retry | `payout_id` как idempotency key |
| Яндекс Пэй | At-least-once, retry | `payment_id` как idempotency key |
| ClickHouse (Analytics) | At-least-once | `event_id` + `ReplacingMergeTree` |

### Dead Letter Queue (DLQ)

- **Топик `gofuture.dlq`:** 3 партиции (по регионам), retention 30 дней.
- **Причина попадания:** после N retry (например, 5) с exponential backoff.
- **Содержимое:** оригинальное событие + метаданные (topic, partition, offset, error, timestamp).
- **Обработка:** ручной разбор или автоматический replay после исправления.

### Идемпотентность потребителей

- **Ключ идемпотентности:** `event_id` (UUID) в заголовке события.
- **Хранилище:** Redis (TTL 24 часа) или таблица `processed_events` в БД сервиса.
- **Проверка:** перед обработкой consumer проверяет, не обработан ли `event_id`. Если да — skip.
- **Для Saga:** `booking_id` + `step` как ключ идемпотентности.

### Гарантии по типам событий

| Тип события | Гарантия | Обоснование |
|---|---|---|
| `BookingCreated` | Exactly-once | Критично для Saga |
| `PaymentAuthorized` | Exactly-once | Финансовая транзакция |
| `DriverLocationUpdated` | At-least-once | Потеря одного location не критична, следующее обновление перезапишет |
| `NotificationSent` | At-least-once | Дубликат уведомления допустим |
| `AnalyticsEvent` | At-least-once | Дубликаты дедуплицируются в ClickHouse |

## Альтернативы

- At-least-once для всех событий — отклонено: дубликаты платежей недопустимы.
- Exactly-once для внешних систем — невозможно без cooperation (двухфазный коммит с банком).
- Без DLQ — отклонено: потеря событий при permanente failure.

## Компромиссы и риски

- Exactly-once добавляет latency (транзакции Kafka) — митигация: батчинг, асинхронная обработка.
- `read_committed` consumer видит только committed-сообщения — задержка до коммита транзакции.
- Идемпотентность через Redis — дополнительная зависимость; TTL 24 часа может не покрыть долгие retry — митигация: TTL 7 дней для критических событий.
- DLQ требует ручного разбора — митигация: алерты, дашборд, автоматический replay для известных ошибок.
- Риск: транзакция Kafka aborted, но потребитель уже прочитал uncommitted (при `read_uncommitted`) — митигация: все потребители обязаны использовать `read_committed`.

## Последствия

- Все продюсеры: `enable.idempotence=true`, `acks=all`.
- Все потребители: `isolation.level=read_committed`, manual commit.
- DLQ — обязательный компонент.
- Идемпотентность — требование к каждому потребителю.
