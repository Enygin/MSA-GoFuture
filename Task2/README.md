# Task2. Event-Driven архитектура GoFuture

## Суть решения

Событийная платформа строится на **Apache Kafka** как едином event bus с партиционированием по регионам (`region_id`). Доменные события (BookingCreated, DriverLocationUpdated, PaymentAuthorized, RideCompleted и др.) публикуются сервисами-продюсерами и потребляются через **Kafka Streams** (для stateless-трансформаций) и **Flink** (для stateful-обработки: динамическое ценообразование, «умное» перераспределение).

Для распределённых транзакций выбран **оркестрированный Saga** (Orchestrator: Booking Saga Coordinator) — централизованное управление сложным потоком поездки с компенсирующими транзакциями.

Надёжная доставка: **exactly-once** через идемпотентного продюсера + транзакции Kafka + `read_committed` изоляция для consumers; для внешних систем — at-least-once с идемпотентными потребителями и DLQ.

Мониторинг: **Prometheus + Grafana + Alertmanager** (уже в стеке GoFuture) + **Kafka JMX Exporter** + **Kafka Lag Exporter** + **OpenTelemetry** для распределённой трассировки.

## Поток событий между сервисами

```mermaid
flowchart LR
    subgraph PROD["Продюсеры"]
        B["Booking"]
        D["Driver"]
        P["Pricing"]
        Pay["Payments"]
        G["Geography"]
        F["Fraud"]
    end

    K["Kafka<br/>(партиционирование по region_id)"]

    subgraph CONS["Потребители"]
        C1["Pricing"]
        C2["Geography"]
        C3["Fraud"]
        C4["Payments"]
        C5["Notification"]
        C6["Analytics"]
    end

    B -->|BookingCreated,<br/>RideCompleted| K
    D -->|DriverLocationUpdated| K
    P -->|SurgeUpdated| K
    Pay -->|PaymentAuthorized| K
    G -->|DriverRebalanced| K
    F -->|FraudCheckCompleted| K

    K -->|BookingCreated| C1
    K -->|DriverLocationUpdated| C2
    K -->|BookingCreated| C3
    K -->|RideCompleted| C4
    K -->|notification.commands| C5
    K -->|analytics.events| C6
```

## Saga: happy path и компенсации

```mermaid
sequenceDiagram
    participant B as Booking
    participant SC as Saga Coordinator
    participant G as Geography
    participant D as Driver
    participant P as Pricing
    participant Pay as Payments
    participant N as Notification

    B->>SC: BookingCreated
    SC->>G: FindDriver
    G-->>SC: DriverFound
    SC->>D: AssignDriver
    D-->>SC: DriverAssigned
    SC->>P: CalculateFare
    P-->>SC: FareCalculated
    SC->>Pay: AuthorizePayment
    Pay-->>SC: PaymentAuthorized
    SC->>B: ConfirmBooking
    B-->>SC: BookingConfirmed
    SC->>N: SendConfirmation

    Note over SC,Pay: При сбое на шаге Payment:<br/>компенсации в обратном порядке
    Pay-->>SC: PaymentFailed
    SC->>D: DriverUnassigned
    SC->>B: BookingCancelled
    SC->>N: SendCancellation
```

## Артефакты

| Артефакт | Что содержит |
|---|---|
| [ADR-007](adr/ADR-007-event-model.md) | Модель доменных событий и схема топиков Kafka с партиционированием по регионам |
| [ADR-008](adr/ADR-008-stream-processing.md) | Потребители: Kafka Streams vs Flink, обоснование выбора |
| [ADR-009](adr/ADR-009-saga.md) | Выбор вида Saga (оркестрация), события и компенсации |
| [ADR-010](adr/ADR-010-reliable-delivery.md) | Механизмы надёжной доставки: exactly-once, идемпотентность, DLQ |
| [ADR-011](adr/ADR-011-monitoring.md) | Подход к мониторингу, список метрик, инструменты |
| [c2-event-platform.puml](diagrams/c2-event-platform.puml) | C2-диаграмма событийной платформы |
