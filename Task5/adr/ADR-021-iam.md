# ADR-021: IAM-система с ролевым доступом и SSO

- **Статус:** Accepted
- **Дата:** 2026-12-23
- **Автор:** Архитектурный комитет GoFuture
- **Связанные ADR:** ADR-020 (Tenant Isolation), ADR-022 (Onboarding), ADR-023 (Monitoring)
- **Связанные артефакты:** [c2-multitenant-platform.puml](../diagrams/c2-multitenant-platform.puml), [roles-matrix.md](../roles-matrix.md)

## Контекст

Мультитенантная платформа требует централизованной IAM-системы с ролевым доступом (RBAC) и SSO. Партнёры должны управлять своими пользователями, но не иметь доступа к данным других партнёров. Платформенная команда должна иметь административный доступ с аудитом. Требуется интеграция с корпоративными IdP партнёров (SAML/OIDC).

## Требования

- Централизованная аутентификация и авторизация.
- RBAC с ролями для партнёров и платформы.
- SSO для партнёров (SAML/OIDC).
- JWT с `tenant_id` и ролями.
- Аудит всех доступов.
- Интеграция с API Gateway и сервисами.
- Поддержка MFA для привилегированных ролей.

## Решение

### Выбор IAM-системы: Keycloak

**Почему Keycloak:**
- Open-source, self-hosted, не вендор-лок.
- Поддержка OIDC, SAML 2.0, LDAP.
- Встроенный RBAC, groups, roles.
- Multi-tenancy через realms (один realm per tenant или общий realm с группами).
- Интеграция с Spring Security, FastAPI, Kong/Envoy.
- Аудит и логирование.

**Альтернативы:** Auth0 (платный, вендор-лок), Okta (платный), AWS Cognito (ограниченная кастомизация), собственное решение (дорого, рискованно).

### Архитектура IAM

```mermaid
flowchart LR
    P["Партнёр<br/>(браузер)"] -->|SSO| KC["Keycloak"]
    KC -->|JWT access token| AG["API Gateway<br/>Kong/Envoy"]
    AG -->|валидация JWT| AG2["Маршрутизация<br/>в сервис"]
    AG2 --> S["Сервис"]
    S --> MW["Middleware"]
    MW -->|tenant_id, roles| RLS["RLS<br/>app.tenant_id"]
```

**Компоненты:**

| Компонент | Назначение |
|---|---|
| **Keycloak** | Аутентификация, выпуск JWT, SSO, управление пользователями |
| **API Gateway** | Валидация JWT, tenant routing, rate limiting |
| **Middleware (в каждом сервисе)** | Извлечение `tenant_id`, `roles` из JWT; установка `app.tenant_id` |
| **Audit Log (Loki)** | Логи всех аутентификаций и авторизаций |

### Ролевая модель (RBAC)

**Роли партнёра:**

| Роль | Описание | Доступ |
|---|---|---|
| `partner_admin` | Администратор партнёра | Управление пользователями, настройками, API keys, просмотр всех данных тенанта |
| `partner_operator` | Оператор | Управление поездками, водителями, просмотр отчётов |
| `partner_analyst` | Аналитик | Просмотр аналитики, отчётов, дашбордов (read-only) |
| `partner_viewer` | Наблюдатель | Просмотр основных данных (read-only, ограниченный) |

**Роли платформы:**

| Роль | Описание | Доступ |
|---|---|---|
| `platform_admin` | Администратор платформы | Управление тенантами, onboarding, глобальные настройки |
| `platform_sre` | SRE | Мониторинг, инциденты, инфраструктура (без доступа к данным тенантов) |
| `platform_support` | Поддержка | Просмотр данных тенантов для диагностики (с аудитом) |

**Детальная матрица доступа:** [roles-matrix.md](../roles-matrix.md).

### JWT-структура

~~~json
{
  "sub": "user-uuid",
  "iss": "https://keycloak.gofuture.com/realms/gofuture",
  "aud": "gofuture-api",
  "exp": 1700000000,
  "tenant_id": "tenant-uuid",
  "region_id": "ru-central1",
  "realm_access": {
    "roles": ["partner_operator"]
  },
  "resource_access": {
    "booking-service": {
      "roles": ["booking:read", "booking:write"]
    }
  }
}
~~~

### SSO для партнёров

- **OIDC:** партнёр настраивает свой IdP (Azure AD, Okta, Google Workspace) → Keycloak Identity Provider Federation.
- **SAML 2.0:** для корпоративных партнёров с SAML IdP.
- **Just-in-time provisioning:** при первом входе через SSO пользователь создаётся в Keycloak с ролью по умолчанию (`partner_viewer`).
- **SCIM:** для автоматической синхронизации пользователей (опционально).

### MFA

- **Обязательна** для `platform_admin`, `platform_sre`, `partner_admin`.
- **Опциональна** для остальных ролей.
- **Методы:** TOTP (Google Authenticator), WebAuthn (FIDO2).

### Аудит

- **Keycloak audit logs:** все аутентификации, неудачные попытки, изменения ролей → Loki.
- **API Gateway access logs:** все запросы с `tenant_id`, `user_id`, `roles` → Loki.
- **Сервисные audit logs:** доступ к чувствительным данным (Payments, Fraud) → Loki.
- **Retention:** 1 год для аудита, 90 дней для операционных логов.

### Интеграция с сервисами

- **API Gateway:** валидация JWT (JWKS endpoint Keycloak), извлечение `tenant_id`, `roles`, передача в headers (`X-Tenant-ID`, `X-User-Roles`).
- **Middleware:** в каждом сервисе — проверка JWT, установка `app.tenant_id` для RLS, проверка ролей на endpoint.
- **Service-to-service:** mTLS + JWT (client credentials grant) для внутренних вызовов.

## Альтернативы

- **Auth0/Okta** — отклонено: платный, вендор-лок, ограниченная кастомизация.
- **AWS Cognito** — отклонено: ограниченная поддержка SAML/OIDC federation, сложность с multi-tenancy.
- **Собственная IAM** — отклонено: дорого, рискованно, не соответствует best practices.
- **Keycloak с realm per tenant** — отклонено: 100+ realms, операционная сложность. Выбран общий realm с группами и `tenant_id` claim.

## Компромиссы и риски

- **Keycloak** — дополнительная инфраструктура (HA, backup). Митигация: managed Keycloak или self-hosted с операционной поддержкой.
- **JWT** не отзывается мгновенно (stateless). Митигация: короткий TTL (15 мин) + refresh token; для критических операций — introspection.
- **Общий realm** с группами — риск ошибки в ролях. Митигация: тесты, аудит, least privilege.
- **SSO federation** — зависимость от IdP партнёра. Митигация: fallback на локальные учётные записи.
- **Риск:** утечка JWT → доступ к данным тенанта. Митигация: короткий TTL, MFA, anomaly detection.

## Последствия

- Keycloak — центральная IAM-система.
- JWT с `tenant_id` и `roles` — обязателен для всех API.
- API Gateway — валидация JWT.
- Middleware — извлечение `tenant_id`, установка RLS.
- Аудит — в Loki с retention 1 год.
- MFA — обязательна для привилегированных ролей.
