# ADR-002: Карта сервисов и доменные границы

- **Статус:** Accepted
- **Дата:** 2026-12-17
- **Автор:** Архитектурный комитет GoFuture
- **Связанные ADR:** ADR-001, ADR-003, ADR-004, ADR-005
- **Связанные артефакты:** [c2-tobe-compatibility.puml](../diagrams/c2-tobe-compatibility.puml)

## Контекст

В монолите 9 доменных компонентов (Booking, Driver, Pricing, Payments, Payouts, Notification, Geography, Analytics, Fraud), но продуктовых команд — 8. Payouts логически относится к домену Driver (команда Driver отвечает за выплаты). Нужно определить 8 сервисов с чёткими границами, владением данными и API-контрактами, соответствующих организационной структуре.

## Требования

- 8 сервисов = 8 продуктовых команд.
- Чёткие доменные границы, владение данными (database per service).
- API-контракты для синхронных и асинхронных взаимодействий.
- Учёт мультитенантности (`tenant_id`) и региональной изоляции (`region_id`).

## Решение

| Сервис | Команда | Ответственность | Владеет данными | Ключевые API |
|---|---|---|---|---|
| **Booking Service** | Booking | Жизненный цикл поездки: создание, назначение, статусы, мультитенантные заказы | `bookings`, `booking_events` (с `tenant_id`, `region_id`) | `POST /rides`, `GET /rides/{id}`, `PATCH /rides/{id}/status` |
| **Driver Service** | Driver | Профили водителей, доступность, выплаты, применение статуса при перераспределении | `drivers`, `driver_locations`, `payouts` | `GET /drivers/{id}`, `PATCH /drivers/{id}/status`, `POST /payouts` |
| **Pricing Service** | Pricing | Динамическое ценообразование, surge-множители, расчёт стоимости | `pricing_rules`, `surge_multipliers`, `fare_cache` (Redis) | `POST /price/estimate`, `GET /pricing/rules` |
| **Payments Service** | Payments | Платежи пассажиров, транзакции, возвраты, партнёрские расчёты | `payments`, `transactions`, `refunds` | `POST /payments`, `GET /payments/{id}`, `POST /refunds` |
| **Notification Service** | Notification | Push (FCM/APNS/Huawei), SMS, email | `notifications`, `device_tokens`, `templates` | `POST /notifications/send` (async) |
| **Geography Service** | Geography | Геопоиск, маршруты, зоны, «умное» перераспределение (алгоритм подбора водителя с учётом «горячих зон») | `geo_zones`, `driver_index` (Elasticsearch) | `GET /geo/search`, `POST /geo/route`, `POST /geo/rebalance` |
| **Analytics Service** | Analytics | Сбор событий, агрегация, отчёты, ML-пайплайны | `events` (ClickHouse), `aggregates` | `POST /events` (async), `GET /analytics/reports` |
| **Fraud Service** | Fraud | Обнаружение мошенничества, скоринг, blacklist | `fraud_rules`, `fraud_scores`, `blacklist` | `POST /fraud/check`, `GET /fraud/rules` |

### Границы и взаимодействия

- **Booking → Pricing:** синхронный запрос цены при создании поездки (критический путь).
- **Booking → Geography:** синхронный запрос доступных водителей и маршрута (критический путь).
- **Booking → Driver:** синхронный запрос профиля водителя (через Geography-индекс).
- **Booking → Payments:** асинхронная инициация платежа после завершения поездки (saga).
- **Booking → Notification:** асинхронная отправка уведомлений (event-driven).
- **Booking → Fraud:** синхронная проверка на мошенничество (критический путь).
- **Driver → Pricing:** синхронный расчёт заработка (не критический путь).
- **Payments → Fraud:** синхронная проверка транзакции (критический путь).
- **Geography → Analytics:** асинхронная отправка метрик (event-driven).
- **Geography → Driver:** «умное» перераспределение — Geography вычисляет рекомендацию, Driver применяет статус водителя.

### Принципы границ

- **Database per service:** каждый сервис владеет своей БД, прямые SQL-запросы к чужим БД запрещены.
- **API-first:** контракты фиксируются в OpenAPI/AsyncAPI до реализации.
- **Мультитенантность:** `tenant_id` присутствует во всех доменных сущностях; изоляция на уровне row-level security или schema-per-tenant (выбор — в ADR-005).
- **Региональная изоляция:** `region_id` в ключевых сущностях; данные не покидают регион.

## Альтернативы

- Объединение Payouts с Payments — отклонено: Payouts — домен Driver, команда Driver отвечает за выплаты.
- Выделение отдельного Payouts-сервиса — отклонено: 9 сервисов при 8 командах создаст организационную нагрузку.
- Объединение Geography и Driver — отклонено: разные профили нагрузки (read-heavy геопоиск vs write-heavy статусы водителей) и разные команды.

## Компромиссы и риски

- Driver Service объединяет профили и выплаты — увеличивает связность, но соответствует организационной структуре. При росте нагрузки на выплаты возможен последующий вынос Payouts в отдельный сервис.
- «Умное» перераспределение распределено между Geography (алгоритм) и Driver (применение статуса) — требует чёткого контракта `POST /geo/rebalance` и может давать eventual consistency при обновлении статуса водителя.
- Мультитенантность усложняет все запросы и миграции, но необходима для партнёрской модели.
- Риск: синхронные вызовы Booking → Pricing/Geography/Fraud на критическом пути создают каскадные отказы — митигация: circuit breaker, таймауты, fallback-кэш.

## Последствия

- Каждая команда владеет своим сервисом, БД и API-контрактом.
- Прямые SQL-запросы между доменами запрещены — только через API или события.
- Архитектурный комитет ревьюит изменения контрактов.
