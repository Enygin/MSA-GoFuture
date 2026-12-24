# Task5. Мультитенантная платформа: изоляция, IAM, onboarding, мониторинг

## Суть решения

Мультитенантность строится на **модели «shared database, separate schema»** с Row-Level Security (RLS) для большинства доменов и **отдельных БД** для критических (Payments, Fraud). Каждый партнёр получает `tenant_id`, который присутствует во всех сущностях и проверяется на уровне БД (RLS), приложения (middleware) и API Gateway (tenant routing).

IAM-система — **Keycloak** (OIDC/SAML) с ролевым доступом (RBAC) и SSO. Роли: `partner_admin`, `partner_operator`, `partner_analyst`, `partner_viewer`, `platform_admin`, `platform_sre`. Доступ к данным — через `tenant_id` claim в JWT и RLS.

Onboarding — **автоматизированный pipeline**: заявка → верификация → создание тенанта → provision инфраструктуры (Terraform) → настройка IAM → выдача доступов → мониторинг. Целевое время — < 1 день.

Мониторинг мультитенантного окружения — **Prometheus + Grafana + Alertmanager** с метками `tenant_id`, `region_id`; отдельные дашборды per-tenant и platform-wide; алерты на нарушение изоляции и SLO.

## Модель изоляции данных

```mermaid
flowchart TD
    T["Тенант (tenant_id)"]
    T --> B["Booking<br/>shared DB + RLS"]
    T --> D["Driver<br/>shared DB + RLS"]
    T --> P["Pricing<br/>shared DB + RLS"]
    T --> G["Geography<br/>shared DB + RLS"]
    T --> N["Notification<br/>shared DB + RLS"]
    T --> A["Analytics<br/>ClickHouse row policy"]
    T --> Pay["Payments<br/>отдельная БД per tenant"]
    T --> F["Fraud<br/>отдельная БД per tenant"]
```

## IAM-поток

```mermaid
flowchart LR
    P["Партнёр"] -->|"SSO"| KC["Keycloak"]
    KC -->|"JWT<br/>(tenant_id, roles)"| GW["API Gateway"]
    GW -->|"валидация JWT"| S["Сервис"]
    S -->|"middleware"| RLS["RLS<br/>app.tenant_id"]
```

## Onboarding нового партнёра

```mermaid
flowchart TD
    A["Заявка"] --> B["Верификация KYC"]
    B -->|"Одобрено"| C["Создание tenant_id"]
    B -->|"Отклонено"| X["Отказ"]
    C --> D["Provision инфраструктуры<br/>(Terraform)"]
    D --> E["Настройка IAM<br/>(Keycloak)"]
    E --> F["Настройка мониторинга"]
    F --> G["Smoke tests"]
    G -->|"Успех"| H["Активация тенанта"]
    G -->|"Ошибка"| R["Откат"]
```

## Артефакты

| Артефакт | Что содержит |
|---|---|
| [ADR-020](adr/ADR-020-tenant-isolation.md) | Модель изоляции данных между партнёрами |
| [ADR-021](adr/ADR-021-iam.md) | IAM-система: Keycloak, RBAC, SSO, JWT claims |
| [ADR-022](adr/ADR-022-onboarding.md) | Автоматизированный onboarding новых партнёров |
| [ADR-023](adr/ADR-023-tenant-monitoring.md) | Мониторинг мультитенантного окружения |
| [roles-matrix.md](roles-matrix.md) | Таблица ролей и уровней доступа к данным |
| [c2-multitenant-platform.puml](diagrams/c2-multitenant-platform.puml) | C2-диаграмма мультитенантной платформы с IAM, мониторингом и onboarding |
| [c3-onboarding-flow.puml](diagrams/c3-onboarding-flow.puml) | C3-диаграмма потока onboarding нового партнёра |
