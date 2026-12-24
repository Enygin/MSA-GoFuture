# Task1. Проектирование доменов GoFuture

## Суть решения

Монолит GoFuture (Django, единая PostgreSQL RDS) декомпозируется на **8 доменных сервисов** по числу продуктовых команд: Booking, Driver, Pricing, Payments, Notification, Geography, Analytics, Fraud. Payouts остаётся в Driver Service — это соответствует команде Driver.

Миграция — **12 месяцев, 4 фазы, нулевой простой** по паттерну Strangler Fig:

1. **Фаза 1 (мес. 1–4):** leaf-сервисы Notification, Analytics, Fraud — низкая связность, нет входящих синхронных зависимостей.
2. **Фаза 2 (мес. 5–6):** read-heavy Geography и Pricing — снимают нагрузку с монолита, допускают eventual consistency.
3. **Фаза 3 (мес. 7–10):** ядро Driver и Payments — критические транзакционные домены.
4. **Фаза 4 (мес. 11–12):** Booking + decommission монолита.

Обратная совместимость обеспечивается API Gateway (versioned routing), Anti-Corruption Layer, CDC dual-write и feature flags. Миграция данных — expand-contract, Debezium CDC, партиционирование, архив в ClickHouse/S3. Мультитенантность (`tenant_id`) и региональная изоляция (`region_id`) заложены во все схемы данных.

## Стратегия миграции: Strangler Fig

### План фаз (12 месяцев)

```mermaid
gantt
    title План миграции Strangler Fig (12 месяцев)
    dateFormat  YYYY-MM
    axisFormat  %b

    section Фаза 1: Leaf
    Notification       :a1, 2026-01, 1M
    Analytics          :a2, 2026-02, 1M
    Fraud (shadow)     :a3, 2026-03, 2M

    section Фаза 2: Read-heavy
    Geography          :b1, 2026-05, 1M
    Pricing            :b2, 2026-06, 1M

    section Фаза 3: Ядро
    Driver             :c1, 2026-07, 2M
    Payments           :c2, 2026-09, 2M

    section Фаза 4: Завершение
    Booking            :d1, 2026-11, 1M
    Decommission       :d2, 2026-12, 1M
```

### Как трафик перетекает от монолита к сервисам

```mermaid
flowchart LR
    U["Пользователи"] --> GW["API Gateway<br/>(versioned routing,<br/>feature flags)"]

    GW -->|"100% → 0%"| M["Монолит<br/>(legacy)"]
    GW -->|"0% → 100%"| S["Новые сервисы<br/>(Notification, Analytics,<br/>Fraud, Geography, Pricing,<br/>Driver, Payments, Booking)"]

    M -.->|"CDC dual-write<br/>(переходный период)"| S
    S -.->|"CDC sync обратно<br/>(для legacy-чтения)"| M
```

Ключевая идея: API Gateway управляет перетоком трафика (100% → 0% для монолита, 0% → 100% для сервисов), а CDC dual-write обеспечивает синхронизацию данных в переходный период. Откат — через feature flag за минуты.

## Артефакты

| Артефакт | Что содержит |
|---|---|
| [ADR-001](adr/ADR-001-nfr.md) | Нефункциональные требования: производительность, доступность, масштабируемость, мультитенантность, регуляторика |
| [ADR-002](adr/ADR-002-service-map.md) | Карта 8 сервисов: ответственность, владение данными, API-контракты, границы взаимодействий |
| [ADR-003](adr/ADR-003-migration-order.md) | Очерёдность выделения сервисов по 4 фазам с обоснованием |
| [ADR-004](adr/ADR-004-c2-tobe.md) | Схема To-Be C2 с API Gateway, ACL, Event Bus, CDC |
| [ADR-005](adr/ADR-005-data-migration.md) | План миграции данных по каждому сервису: expand-contract, CDC, партиционирование, архив |
| [ADR-006](adr/ADR-006-backward-compatibility.md) | Механизмы обратной совместимости: versioned routing, ACL, dual-write, feature flags, контрактные тесты |
| [c2-tobe-compatibility.puml](diagrams/c2-tobe-compatibility.puml) | Исходник C2-диаграммы |

## Ключевые метрики успеха

- MTTR < 30 минут (было > 4 часов).
- Доступность критических сервисов 99,95%.
- 500 000 конкурентных поездок без каскадных отказов.
- Время сборки < 5 минут на сервис (было > 30 минут).
- Time-to-market 2 недели.
- Горизонтальное масштабирование в 3+ регионах (текущий, ЮВА, Южная Америка).