# ADR-020: Модель изоляции данных между партнёрами

- **Статус:** Accepted
- **Дата:** 2026-12-23
- **Автор:** Архитектурный комитет GoFuture
- **Связанные ADR:** ADR-002 (Service Map), ADR-005 (Data Migration), ADR-021 (IAM), ADR-023 (Monitoring)
- **Связанные артефакты:** [c2-multitenant-platform.puml](../diagrams/c2-multitenant-platform.puml)

## Контекст

GoFuture запускает решения для партнёров в новых регионах с полной изоляцией данных и кастомизацией функциональности. Партнёры — локальные такси-сервисы, банки, e-commerce. Каждый партнёр — тенант с собственными пользователями, водителями, поездками и настройками. Требуется изоляция данных между тенантами, кастомизация функциональности и масштабирование до сотен партнёров.

## Требования

- Полная изоляция данных между партнёрами (tenant A не видит данные tenant B).
- Кастомизация функциональности (feature flags, конфигурация).
- Масштабирование до 100+ тенантов.
- Соответствие regulatory требованиям (данные региона не покидают регион).
- Минимизация стоимости и операционной сложности.
- Поддержка разных моделей изоляции для разных доменов (критические vs некритические).

## Решение

### Гибридная модель изоляции

| Домен | Модель изоляции | Обоснование |
|---|---|---|
| **Booking** | Shared DB, separate schema + RLS | Высокая нагрузка, нужна эффективность; RLS обеспечивает изоляцию |
| **Driver** | Shared DB, separate schema + RLS | Аналогично Booking |
| **Pricing** | Shared DB, separate schema + RLS | Аналогично Booking |
| **Geography** | Shared DB, separate schema + RLS | Аналогично Booking |
| **Notification** | Shared DB, separate schema + RLS | Аналогично Booking |
| **Analytics** | Shared DB (ClickHouse), `tenant_id` в ключе + row policy | ClickHouse не поддерживает RLS в полном смысле; используется row policy |
| **Payments** | **Отдельная БД per tenant** | PCI DSS, финансовая изоляция, regulatory |
| **Fraud** | **Отдельная БД per tenant** | Чувствительные данные, изоляция скоринга |

### Принципы изоляции

**1. `tenant_id` во всех сущностях**
- Каждая таблица содержит `tenant_id` (UUID).
- Первичные ключи — составные: `(tenant_id, id)`.
- Индексы — по `tenant_id` first.

**2. Row-Level Security (RLS)**
- PostgreSQL RLS: политика `USING (tenant_id = current_setting('app.tenant_id')::uuid)`.
- `app.tenant_id` устанавливается middleware при каждом запросе из JWT claim.
- Приложение не может обойти RLS (даже при SQL-инъекции).

**3. Middleware в приложении**
- Извлекает `tenant_id` из JWT (Keycloak claim).
- Устанавливает `app.tenant_id` в сессии БД.
- Проверяет, что запрос содержит `tenant_id` (для API).

**4. API Gateway tenant routing**
- `X-Tenant-ID` header или JWT claim.
- Маршрутизация в регион, где тенант зарегистрирован (regulatory).
- Rate limiting per tenant.

**5. Separate schema для кастомизации**
- Каждый тенант имеет схему `tenant_<id>` для кастомных таблиц (настройки, feature flags).
- Shared таблицы — в схеме `public` с RLS.

### Кастомизация функциональности

| Механизм | Что кастомизируется | Где хранится |
|---|---|---|
| **Feature flags** | Включение/выключение функций per tenant | `tenant_settings` (shared schema) |
| **Pricing rules** | Кастомные правила ценообразования | `pricing_rules` с `tenant_id` |
| **Notification templates** | Шаблоны уведомлений | `notification_templates` с `tenant_id` |
| **Branding** | Логотипы, цвета, домены | S3 + `tenant_branding` |
| **API keys** | Партнёрские API keys | `tenant_api_keys` (хэшированные) |

### Изоляция в Kafka

- **Топики:** общие топики с `tenant_id` в ключе партиции (`tenant_id:region_id`).
- **Consumer groups:** per-tenant consumer groups для изоляции обработки.
- **ACL:** Kafka ACL ограничивает доступ consumer group к топикам.
- **Schema Registry:** схемы общие, но `tenant_id` обязателен в событиях.

### Изоляция в S3

- **Bucket per tenant:** `gofuture-tenant-<id>-<region>`.
- **IAM policies:** доступ только к своему bucket.
- **Encryption:** SSE-KMS с ключом per tenant (опционально).

### Изоляция в ClickHouse

- **Row policy:** `CREATE ROW POLICY tenant_isolation ON rides_fact FOR SELECT USING tenant_id = currentUser()`.
- **User per tenant:** `tenant_<id>` с доступом только к своим строкам.
- **Отдельные витрины:** для критических отчётов — материализованные представления per tenant.

### Regulatory compliance

- **Региональная изоляция:** данные тенанта хранятся в регионе регистрации (ADR-016).
- **Трансграничная передача:** только с SCCs/BCRs.
- **Аудит:** логи доступа к данным тенанта — в Loki с `tenant_id` меткой.

## Альтернативы

- **Database per tenant для всех доменов** — отклонено: 100+ тенантов × 8 доменов = 800+ БД, операционная сложность, стоимость.
- **Shared DB, shared schema без RLS** — отклонено: риск утечки данных, не соответствует regulatory.
- **Schema per tenant для всех доменов** — отклонено: миграции схем × 100 тенантов, сложность.
- **Отдельный кластер per tenant** — отклонено: избыточная стоимость, не масштабируется.

## Компромиссы и риски

- **Гибридная модель** — разные подходы для разных доменов. Митигация: единые шаблоны IaC, документация.
- **RLS** добавляет latency (~1–2 мс на запрос). Митигация: индексы по `tenant_id`, кеширование.
- **Separate DB для Payments/Fraud** — 100+ БД. Митигация: автоматизация provisioning (Terraform), мониторинг.
- **ClickHouse row policy** — не такая строгая, как RLS. Митигация: user per tenant + row policy + аудит.
- **Риск:** ошибка в middleware → `app.tenant_id` не установлен → RLS блокирует все запросы. Митигация: fallback, алерты, тесты.
- **Риск:** tenant_id в Kafka ключе → перекос партиций при доминировании одного тенанта. Митигация: мониторинг lag, ребалансировка.

## Последствия

- `tenant_id` — обязательное поле во всех доменных сущностях.
- RLS — включён на всех shared таблицах.
- Payments/Fraud — отдельные БД per tenant.
- API Gateway — tenant routing.
- Kafka — `tenant_id` в ключе партиции.
- S3 — bucket per tenant.
- ClickHouse — row policy + user per tenant.
