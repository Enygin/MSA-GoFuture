# ADR-009: Выбор вида Saga и события

- **Статус:** Accepted
- **Дата:** 2026-12-18
- **Автор:** Архитектурный комитет GoFuture
- **Связанные ADR:** ADR-007, ADR-008, ADR-010
- **Связанные артефакты:** [c2-event-platform.puml](../diagrams/c2-event-platform.puml)

## Контекст

Поездка — распределённая транзакция: создание брони → назначение водителя → авторизация платежа → завершение поездки → выплата. Каждый шаг — локальная транзакция в своём сервисе. При сбое на любом шаге нужна компенсация. Монолит использовал единую БД с ACID, но после декомпозиции ACID-транзакция через несколько БД невозможна.

## Требования

- Обеспечить согласованность распределённой транзакции «поездка».
- Компенсации при сбое на любом шаге.
- Централизованное управление состоянием Saga.
- Exactly-once для событий Saga.
- Возможность отката и восстановления после сбоя оркестратора.

## Решение

**Оркестрированный Saga** (Orchestration) с центральным координатором **Booking Saga Coordinator**.

### Почему оркестрация, а не хореография

| Критерий | Оркестрация | Хореография |
|---|---|---|
| Сложность потока | Централизованное управление, чёткий flow | Event spaghetti при >4 шагах |
| Отладка | Единая точка состояния | Распределённая трассировка сложна |
| Компенсации | Оркестратор инициирует в правильном порядке | Каждый сервис должен знать, когда компенсировать |
| Восстановление после сбоя | Состояние в `saga.state` (compacted topic) | Нет центрального состояния |
| **Выбор** | **✅ Да** | ❌ Нет |

Поездка включает 5+ шагов с ветвлениями (водитель не найден, платёж отклонён, поездка отменена). Оркестрация даёт централизованное состояние и предсказуемые компенсации.

### Участники Saga

| Участник | Роль | Компенсация |
|---|---|---|
| **Booking Saga Coordinator** | Оркестратор: управляет потоком, хранит состояние | — |
| **Booking Service** | Создание брони, статусы | `BookingCancelled` |
| **Geography Service** | Поиск водителя, «умное» перераспределение | `DriverReleased` |
| **Driver Service** | Назначение водителя, статус | `DriverUnassigned` |
| **Pricing Service** | Расчёт цены | `PriceInvalidated` |
| **Payments Service** | Авторизация платежа | `PaymentRefunded` |
| **Fraud Service** | Проверка на мошенничество | — (read-only) |
| **Notification Service** | Уведомления | — (best-effort) |

### Поток Saga (happy path)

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
    SC->>G: FindDriver(booking_id, region_id)
    G-->>SC: DriverFound(driver_id, eta)
    SC->>D: AssignDriver(booking_id, driver_id)
    D-->>SC: DriverAssigned
    SC->>P: CalculateFare(booking_id, route)
    P-->>SC: FareCalculated(amount)
    SC->>Pay: AuthorizePayment(booking_id, amount)
    Pay-->>SC: PaymentAuthorized
    SC->>B: ConfirmBooking(booking_id)
    B-->>SC: BookingConfirmed
    SC->>N: SendConfirmation
```

### Компенсации (при сбое)

| Сбой на шаге | Компенсация |
|---|---|
| Driver не найден | `BookingCancelled` → Notification |
| Payment отклонён | `DriverUnassigned` → `BookingCancelled` → Notification |
| Fraud-проверка не пройдена | `PaymentRefunded` (если авторизован) → `DriverUnassigned` → `BookingCancelled` |
| Booking не подтверждён | `PaymentRefunded` → `DriverUnassigned` → `BookingCancelled` |

**Порядок компенсаций:** обратный порядку успешных шагов.

### Состояние Saga

- **Топик `gofuture.saga.state`:** compacted, ключ `booking_id`, значение — JSON/Avro с полями: `saga_id`, `booking_id`, `current_step`, `status`, `compensations`, `created_at`, `updated_at`.
- **Восстановление:** при рестарте оркестратор читает `saga.state` и продолжает с последнего шага.
- **Идемпотентность:** каждый шаг идемпотентен по `booking_id` + `step`.

### События Saga

| Событие | Направление | Описание |
|---|---|---|
| `SagaStarted` | Coordinator → `saga.state` | Начало Saga |
| `SagaStepCompleted` | Coordinator → `saga.state` | Шаг завершён |
| `SagaCompensating` | Coordinator → `saga.state` | Начало компенсации |
| `SagaCompleted` | Coordinator → `saga.state` | Успешное завершение |
| `SagaFailed` | Coordinator → `saga.state` | Провал после компенсаций |

## Альтернативы

- Хореография — отклонено: сложность потока, event spaghetti, сложность компенсаций.
- Двухфазный коммит (2PC) — отклонено: блокировки, низкая доступность, не подходит для длительных транзакций.
- Без Saga, только eventual consistency — отклонено: бизнес требует «всё или ничего» для поездки.

## Компромиссы и риски

- Оркестратор — единая точка отказа — митигация: state в Kafka (compacted), рестарт с восстановлением, multiple instances с partition assignment по `booking_id`.
- Оркестратор добавляет latency (дополнительный hop) — митигация: асинхронная обработка, параллельные шаги где возможно.
- Компенсации — не магический rollback, а новая бизнес-логика — требуется тщательное тестирование.
- Риск: компенсация не выполнена (сервис недоступен) — митигация: retry с backoff, DLQ для неудачных компенсаций, алерт.

## Последствия

- Booking Saga Coordinator — новый сервис (или компонент Booking Service).
- Все шаги Saga идемпотентны.
- `saga.state` — compacted topic, retention 30 дней.
- Компенсации тестируются в integration-тестах.
