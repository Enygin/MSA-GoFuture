# ADR-022: Автоматизированный onboarding новых партнёров

- **Статус:** Accepted
- **Дата:** 2026-12-23
- **Автор:** Архитектурный комитет GoFuture
- **Связанные ADR:** ADR-020 (Tenant Isolation), ADR-021 (IAM), ADR-023 (Monitoring)
- **Связанные артефакты:** [c3-onboarding-flow.puml](../diagrams/c3-onboarding-flow.puml)

## Контекст

GoFuture стремится быстро запускать решения для партнёров в новых регионах. Ручной onboarding (создание БД, настройка IAM, provision инфраструктуры) занимает недели и не масштабируется. Требуется автоматизированный pipeline, который за < 1 день создаёт тенанта, provision инфраструктуру, настраивает IAM и выдаёт доступы.

## Требования

- Автоматизированный onboarding < 1 день.
- Provision инфраструктуры (БД, Kafka, S3, ClickHouse) per tenant.
- Настройка IAM (роли, SSO, API keys).
- Верификация партнёра (KYC, юридическая проверка).
- Аудит всех шагов.
- Возможность отката при ошибке.
- Мониторинг статуса onboarding.

## Решение

### Pipeline onboarding

**Этапы:**

| Этап | Действие | Ответственный | Время |
|---|---|---|---|
| 1 | Заявка на onboarding (форма) | Партнёр | — |
| 2 | Верификация (KYC, юридическая проверка) | Platform Admin | 1–2 дня |
| 3 | Создание тенанта (tenant_id, регион) | Onboarding Service (авто) | < 1 мин |
| 4 | Provision инфраструктуры (Terraform) | Onboarding Service (авто) | < 30 мин |
| 5 | Настройка IAM (Keycloak realm/groups, роли) | Onboarding Service (авто) | < 5 мин |
| 6 | Выдача доступов (API keys, SSO) | Onboarding Service (авто) | < 5 мин |
| 7 | Настройка мониторинга (дашборды, алерты) | Onboarding Service (авто) | < 5 мин |
| 8 | Верификация (smoke tests) | Onboarding Service (авто) | < 10 мин |
| 9 | Активация тенанта | Platform Admin | < 1 мин |

**Целевое время:** < 1 день (с учётом верификации).

### Компоненты

| Компонент | Назначение |
|---|---|
| **Onboarding Portal** | Веб-форма для заявки, статус onboarding |
| **Onboarding Service** | Оркестратор pipeline (Temporal / Argo Workflows) |
| **Terraform** | Provision инфраструктуры (БД, Kafka, S3, ClickHouse) |
| **Keycloak Admin API** | Создание групп, ролей, пользователей |
| **Tenant Registry** | Реестр тенантов (tenant_id, регион, статус, конфигурация) |
| **Monitoring Provisioner** | Создание дашбордов и алертов per tenant |
| **Audit Log** | Логи всех шагов onboarding |

### Оркестрация: Temporal / Argo Workflows

**Почему Temporal:**
- Долгоживущие workflow с retry и compensation.
- Видимость состояния каждого шага.
- Автоматический retry при transient errors.
- Поддержка saga-паттерна для отката.

**Альтернатива:** Argo Workflows (Kubernetes-native, но менее гибкий для compensation).

### Provision инфраструктуры (Terraform)

**Для каждого тенанта:**

| Ресурс | Модель | Terraform module |
|---|---|---|
| **PostgreSQL (Booking, Driver, Pricing, Geography, Notification)** | Shared DB, separate schema | `tenant-schema` |
| **PostgreSQL (Payments, Fraud)** | Отдельная БД | `tenant-db` |
| **Kafka** | Общие топики, `tenant_id` в ключе | `tenant-kafka-acl` |
| **S3** | Bucket per tenant | `tenant-s3-bucket` |
| **ClickHouse** | Row policy + user per tenant | `tenant-clickhouse-user` |
| **Redis** | Shared, key prefix `tenant:<id>:` | `tenant-redis-prefix` |

**Terraform state:** хранится в S3 с блокировкой (DynamoDB/Postgres).

### Настройка IAM (Keycloak Admin API)

- **Группа:** `tenant_<id>` в Keycloak.
- **Роли:** `partner_admin`, `partner_operator`, `partner_analyst`, `partner_viewer` — назначены группе.
- **Пользователь-администратор:** создаётся с ролью `partner_admin`, отправляется invite email.
- **SSO:** настройка Identity Provider Federation (OIDC/SAML) для IdP партнёра.
- **API keys:** генерируются для партнёрского API, хэшируются и сохраняются в `tenant_api_keys`.

### Выдача доступов

- **API keys:** `client_id` + `client_secret` (хэшированный), scopes по ролям.
- **SSO:** ссылка на Keycloak login с realm/groups.
- **Документация:**自动生成 OpenAPI spec для партнёрского API.

### Мониторинг onboarding

- **Статус:** `pending_verification`, `provisioning`, `iam_setup`, `active`, `failed`.
- **Метрики:** время каждого этапа, количество failed onboarding, retry count.
- **Алерты:** onboarding > 1 дня → P2; failed → P1.

### Откат (compensation)

При ошибке на любом этапе:
- **Terraform destroy** для provision ресурсов.
- **Keycloak:** удаление группы и пользователей.
- **Tenant Registry:** статус `failed`, причина.
- **Аудит:** запись о откате.

### Безопасность

- **Верификация партнёра:** KYC (юридическое лицо, документы), проверка санкций.
- **Least privilege:** минимальные права при создании.
- **Аудит:** все действия логируются в Loki.
- **Шифрование:** API keys, client secrets — хэшированные.

## Альтернативы

- **Ручной onboarding** — отклонено: недели, не масштабируется.
- **Onboarding без верификации** — отклонено: риск мошенничества, regulatory.
- **Provision вручную через Terraform** — отклонено: ошибки, невоспроизводимость.
- **Единый шаблон для всех тенантов без кастомизации** — отклонено: партнёры требуют кастомизацию.

## Компромиссы и риски

- **Temporal** — дополнительная инфраструктура. Митигация: managed Temporal или self-hosted с поддержкой.
- **Terraform** для каждого тенанта — state管理 сложен при 100+ тенантах. Митигация: Terraform Cloud/Enterprise, workspaces per tenant.
- **Верификация** занимает 1–2 дня — не автоматизируется полностью. Митигация: предварительная проверка документов, автоматические KYC-сервисы.
- **Риск:** ошибка в Terraform module → provision fails. Митигация: тесты module, canary onboarding.
- **Риск:** откат неполный → orphaned resources. Митигация:定期 audit, cleanup jobs.

## Последствия

- Onboarding Service — новый сервис (Temporal workflow).
- Terraform modules — обязательны для каждого ресурса.
- Keycloak Admin API — интеграция для IAM.
- Tenant Registry — реестр всех тенантов.
- Мониторинг onboarding — дашборд в Grafana.
