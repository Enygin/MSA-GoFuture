# GoFuture. Микросервисная архитектура — итоговый кейс

## О кейсе

«GoFuture» — платформа для агрегирования такси: пассажирское и водительское приложения, веб-портал для корпоративных клиентов. Компания столкнулась с критическими ограничениями монолитной архитектуры (Django, единая PostgreSQL RDS): не справляется с масштабированием при экспансии в Юго-Восточную Азию и Южную Америку, пиковые нагрузки >100k активных поездок вызывают каскадные отказы, разработка новых функций затягивается минимум на полгода, MTTR > 4 часов.

## Бизнес-требования

- Обработка 500 000 конкурентных поездок.
- Горизонтальное масштабирование в нескольких географических регионах.
- 99,95% доступности критических сервисов.
- Сокращение time-to-market новых функций до 2 недель.
- Соответствие локальным регуляторным требованиям.
- Динамическое ценообразование в реальном времени.
- «Умное» перераспределение водителей (ожидание подходящего водителя вместо ближайшего).
- Интеграция с локальными платёжными и картографическими сервисами.

## Исходное состояние

Монолит GoFuture (Django, единая PostgreSQL RDS) описан в [case-description.md](case-description.md) и на схемах [current-state/](current-state/): [C1](current-state/c1-context.png), [C2](current-state/c2-containers.png), [C3](current-state/c3-components.png).

## Как читать репозиторий

1. [case-description.md](case-description.md) — контекст и требования.
2. [current-state/](current-state/) — схемы монолита (C1, C2, C3).
3. Этот README — обзор решения и навигация.
4. Task1 → Task5 — детали по каждой задаче (ADR + диаграммы).

## Сквозной сценарий: одна поездка через все решения

```mermaid
sequenceDiagram
    participant P as Пассажир
    participant GW as API Gateway<br/>(Task1, Task5)
    participant B as Booking<br/>(Task1)
    participant K as Kafka<br/>(Task2)
    participant G as Geography<br/>(Task1, Task2)
    participant Pr as Pricing<br/>(Task1, Task2)
    participant Pay as Payments<br/>(Task1)
    participant F as Fraud<br/>(Task1)
    participant N as Notification<br/>(Task1)
    participant CH as ClickHouse<br/>(Task4)
    participant ML as ML Platform<br/>(Task4)

    P->>GW: POST /rides (JWT, tenant_id)
    GW->>B: Маршрутизация (Task5: tenant routing)
    B->>K: BookingCreated (Task2)
    K->>G: FindDriver (Task2: Saga)
    G-->>K: DriverFound
    K->>Pr: CalculateFare
    Pr-->>K: FareCalculated
    K->>F: FraudCheck
    F-->>K: FraudCheckCompleted
    K->>Pay: AuthorizePayment
    Pay-->>K: PaymentAuthorized
    K->>B: ConfirmBooking
    B->>N: SendConfirmation
    K->>CH: События для BI (Task4)
    CH->>ML: Фичи для моделей (Task4)
    Note over GW,Pay: Task3: запрос обработан<br/>в регионе пользователя
```

## Ключевые архитектурные развилки

```mermaid
flowchart TD
    Q1{"Как декомпозировать<br/>монолит?"}
    Q1 -->|"Strangler Fig<br/>12 мес, 0 простоя"| A1["✅ Выбрано<br/>ADR-003"]
    Q1 -->|"Big Bang"| A2["❌ Отклонено"]

    Q2{"Как обрабатывать<br/>события?"}
    Q2 -->|"Kafka Streams + Flink"| B1["✅ Выбрано<br/>ADR-008"]
    Q2 -->|"Только Kafka Streams"| B2["❌ Отклонено"]
    Q2 -->|"Только Flink"| B3["❌ Отклонено"]

    Q3{"Как изолировать<br/>тенантов?"}
    Q3 -->|"Гибрид: RLS +<br/>отдельные БД"| C1["✅ Выбрано<br/>ADR-020"]
    Q3 -->|"DB per tenant<br/>для всех"| C2["❌ Отклонено"]
    Q3 -->|"Shared schema<br/>без RLS"| C3["❌ Отклонено"]
```

## Архитектурные слои решения

```mermaid
flowchart TD
    subgraph L1["Доменный слой (Task1)"]
        D["8 сервисов<br/>Booking, Driver, Pricing,<br/>Payments, Notification,<br/>Geography, Analytics, Fraud"]
    end

    subgraph L2["Событийный слой (Task2)"]
        E["Kafka + Flink<br/>Saga, exactly-once"]
    end

    subgraph L3["Инфраструктурный слой (Task3)"]
        I["4 региона<br/>репликация, failover"]
    end

    subgraph L4["Слой данных (Task4)"]
        DA["ClickHouse, S3,<br/>Feature Store, MLflow"]
    end

    subgraph L5["Слой тенантов (Task5)"]
        T["RLS, Keycloak,<br/>onboarding, мониторинг"]
    end

    D -->|"публикуют события"| E
    E -->|"реплицируются между регионами"| I
    E -->|"питают пайплайн"| DA
    D -->|"tenant_id в схемах"| T
    I -->|"регион тенанта"| T
    DA -->|"метрики с tenant_id"| T
```

## Трассируемость бизнес-требований

```mermaid
flowchart LR
    subgraph REQ["Бизнес-требования"]
        R1["500k поездок"]
        R2["99,95% доступности"]
        R3["Мультирегиональность"]
        R4["Time-to-market 2 нед"]
        R5["Динамическое ценообразование"]
        R6["Умное перераспределение"]
        R7["Регуляторика"]
    end

    subgraph SOL["Где решено"]
        S1["ADR-001, ADR-007,<br/>ADR-008"]
        S2["ADR-001, ADR-015"]
        S3["ADR-012, ADR-013,<br/>ADR-014"]
        S4["ADR-003, ADR-006"]
        S5["ADR-007, ADR-018"]
        S6["ADR-002, ADR-008"]
        S7["ADR-016, ADR-020"]
    end

    R1 --> S1
    R2 --> S2
    R3 --> S3
    R4 --> S4
    R5 --> S5
    R6 --> S6
    R7 --> S7
```

## Структура репозитория

| Раздел | Содержание |
|---|---|
| [case-description.md](case-description.md) | Полное описание кейса GoFuture: компания, требования, ландшафт, стек, цели, риски, метрики |
| [current-state/](current-state/) | Исходные схемы текущего состояния (монолит): C1, C2, C3 — исходники `.puml` и рендеры `.png` для вставки в markdown |
| [Task1/](Task1/) | Проектирование доменов: NFR, карта сервисов, очерёдность, C2 To-Be, миграция данных, обратная совместимость |
| [Task2/](Task2/) | Event-Driven архитектура: доменные события, топики Kafka, Kafka Streams/Flink, Saga, надёжная доставка, мониторинг |
| [Task3/](Task3/) | Глобальное развёртывание: выбор регионов, репликация, геомаршрутизация, failover, комплаенс, инструменты защиты |
| [Task4/](Task4/) | Платформа данных для ML и BI: пайплайн, качество данных, Feature Store, DataLens |
| [Task5/](Task5/) | Мультитенантная платформа: изоляция данных, IAM (Keycloak), onboarding, мониторинг тенантов |

## Решения по задачам

### Task1. Проектирование доменов

| Решение | Артефакт |
|---|---|
| NFR: производительность, доступность, масштабируемость, мультитенантность, регуляторика | [ADR-001](Task1/adr/ADR-001-nfr.md) |
| 8 сервисов = 8 команд; Payouts в Driver; database per service; `tenant_id`/`region_id` | [ADR-002](Task1/adr/ADR-002-service-map.md) |
| Очерёдность: leaf → read-heavy → ядро → Booking + decommission | [ADR-003](Task1/adr/ADR-003-migration-order.md) |
| C2 To-Be: API Gateway, ACL, Event Bus, CDC, 8 сервисов | [ADR-004](Task1/adr/ADR-004-c2-tobe.md) |
| Миграция данных: expand-contract, Debezium, партиционирование, архив | [ADR-005](Task1/adr/ADR-005-data-migration.md) |
| Обратная совместимость: versioned routing, ACL, dual-write, feature flags, контрактные тесты | [ADR-006](Task1/adr/ADR-006-backward-compatibility.md) |

### Task2. Event-Driven архитектура

| Решение | Артефакт |
|---|---|
| Доменные события (BookingCreated, DriverLocationUpdated и др.); топики Kafka с партиционированием по `region_id`; Schema Registry | [ADR-007](Task2/adr/ADR-007-event-model.md) |
| Kafka Streams для stateless/light, Flink для тяжёлого stateful; exactly-once в обоих | [ADR-008](Task2/adr/ADR-008-stream-processing.md) |
| Оркестрированный Saga (Booking Saga Coordinator); события и компенсации; `saga.state` compacted | [ADR-009](Task2/adr/ADR-009-saga.md) |
| Exactly-once для внутренних, at-least-once + идемпотентность для внешних; DLQ | [ADR-010](Task2/adr/ADR-010-reliable-delivery.md) |
| Мониторинг: Prometheus, Grafana, Alertmanager, JMX Exporter, Lag Exporter, OpenTelemetry | [ADR-011](Task2/adr/ADR-011-monitoring.md) |

### Task3. Глобальное развёртывание

| Решение | Артефакт |
|---|---|
| 4 региона: `ru-central1`, `kz1`, `sg1`, `br1`; active-active | [ADR-012](Task3/adr/ADR-012-region-selection.md) |
| Semi-sync внутри региона; Debezium CDC + MirrorMaker между регионами; разрешение конфликтов | [ADR-013](Task3/adr/ADR-013-data-replication.md) |
| Global LB (anycast), latency-based DNS, Yandex Cloud Router (BGP), tenant routing | [ADR-014](Task3/adr/ADR-014-geo-routing.md) |
| Failover: точки отказа, таблица сценариев, RTO < 5 мин, RPO < 1 мин | [ADR-015](Task3/adr/ADR-015-failover.md) |
| Комплаенс: 152-ФЗ, PDPA, LGPD, локализация, SCCs/BCRs | [ADR-016](Task3/adr/ADR-016-compliance.md) |
| WAF, DDoS, Security Groups, NGFW; красным выделены инструменты защиты | [ADR-017](Task3/adr/ADR-017-security-tools.md) |

### Task4. Платформа данных для ML и BI

| Решение | Артефакт |
|---|---|
| Kafka → Flink (валидация) → ClickHouse / S3 / Feature Store → DataLens / MLflow | [ADR-018](Task4/adr/ADR-018-data-pipeline.md) |
| 4 слоя качества: schema validation, потоковая валидация, aggregate canary, ML drift | [ADR-019](Task4/adr/ADR-019-data-quality.md) |

### Task5. Мультитенантная платформа

| Решение | Артефакт |
|---|---|
| Гибридная изоляция: shared DB + RLS; отдельные БД для Payments/Fraud; Kafka `tenant_id`; S3 bucket per tenant | [ADR-020](Task5/adr/ADR-020-tenant-isolation.md) |
| Keycloak: OIDC/SAML, RBAC, SSO, MFA, JWT с `tenant_id` и ролями | [ADR-021](Task5/adr/ADR-021-iam.md) |
| Onboarding: Temporal + Terraform + Keycloak Admin API; < 1 день | [ADR-022](Task5/adr/ADR-022-onboarding.md) |
| Мониторинг с метками `tenant_id`; алерты на RLS violations; cost per tenant | [ADR-023](Task5/adr/ADR-023-tenant-monitoring.md) |
| Матрица ролей и доступа | [roles-matrix.md](Task5/roles-matrix.md) |

## Сквозные принципы

```mermaid
flowchart TD
    ROOT["GoFuture"]
    ROOT --> MT["Мультитенантность<br/>tenant_id, RLS, tenant routing"]
    ROOT --> RI["Региональная изоляция<br/>region_id, 4 региона,<br/>данные не покидают регион"]
    ROOT --> REL["Надёжность<br/>exactly-once, Saga,<br/>failover RTO < 5 мин"]
    ROOT --> OBS["Наблюдаемость<br/>Prometheus, Grafana,<br/>OpenTelemetry"]
    ROOT --> SEC["Безопасность<br/>WAF, DDoS, NGFW,<br/>Keycloak, JWT, SSO, MFA"]
    ROOT --> COMP["Комплаенс<br/>152-ФЗ, PDPA, LGPD,<br/>SCCs/BCRs"]
```

- **Мультитенантность:** `tenant_id` во всех доменных сущностях, RLS, tenant routing в API Gateway.
- **Региональная изоляция:** `region_id` в ключевых сущностях; данные не покидают регион.
- **Надёжность:** exactly-once для критических событий, at-least-once + идемпотентность для внешних.
- **Наблюдаемость:** Prometheus, Grafana, Alertmanager, Loki, OpenTelemetry; метки `tenant_id`, `region_id`.
- **Безопасность:** WAF, DDoS, Security Groups, NGFW; Keycloak, JWT, SSO, MFA; аудит в Loki.
- **Комплаенс:** локализация данных, SCCs/BCRs, DPO в каждом регионе.

## Ключевые метрики

| Метрика | Целевое значение |
|---|---|
| Конкурентные поездки | 500 000 |
| Доступность критических сервисов | 99,95% |
| MTTR | < 30 минут |
| RTO (failover) | < 5 минут |
| RPO (Payments/Booking) | < 1 минута |
| Время сборки | < 5 минут на сервис |
| Time-to-market | 2 недели |
| Регионы | 4 (`ru-central1`, `kz1`, `sg1`, `br1`) |
| Время onboarding партнёра | < 1 день |

## Навигация по ADR

| ADR | Тема | Задача |
|---|---|---|
| ADR-001 | Нефункциональные требования | Task1 |
| ADR-002 | Карта сервисов и доменные границы | Task1 |
| ADR-003 | Очерёдность выделения сервисов | Task1 |
| ADR-004 | Схема To-Be C2 | Task1 |
| ADR-005 | План миграции данных | Task1 |
| ADR-006 | Механизмы обратной совместимости | Task1 |
| ADR-007 | Модель доменных событий и топики Kafka | Task2 |
| ADR-008 | Kafka Streams vs Flink | Task2 |
| ADR-009 | Saga: вид и события | Task2 |
| ADR-010 | Надёжная доставка | Task2 |
| ADR-011 | Мониторинг событийной платформы | Task2 |
| ADR-012 | Выбор регионов | Task3 |
| ADR-013 | Репликация данных | Task3 |
| ADR-014 | Геомаршрутизация | Task3 |
| ADR-015 | Failover | Task3 |
| ADR-016 | Комплаенс | Task3 |
| ADR-017 | Инструменты защиты (WAF, Firewall) | Task3 |
| ADR-018 | Пайплайн данных для ML и BI | Task4 |
| ADR-019 | Качество данных | Task4 |
| ADR-020 | Изоляция данных между партнёрами | Task5 |
| ADR-021 | IAM: Keycloak, RBAC, SSO | Task5 |
| ADR-022 | Onboarding новых партнёров | Task5 |
| ADR-023 | Мониторинг мультитенантного окружения | Task5 |
