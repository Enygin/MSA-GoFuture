# ADR-023: Мониторинг мультитенантного окружения

- **Статус:** Accepted
- **Дата:** 2026-12-23
- **Автор:** Архитектурный комитет GoFuture
- **Связанные ADR:** ADR-011 (Monitoring), ADR-020 (Tenant Isolation), ADR-021 (IAM)
- **Связанные артефакты:** [c2-multitenant-platform.puml](../diagrams/c2-multitenant-platform.puml)

## Контекст

Мультитенантная платформа обслуживает 100+ партнёров. Мониторинг должен: (1) показывать здоровье платформы в целом; (2) показывать метрики каждого тенанта; (3) обнаруживать нарушения изоляции; (4) алертить при деградации SLO тенанта. Существующий стек Prometheus/Grafana/Alertmanager (Task2, ADR-011) расширяется метками `tenant_id`.

## Требования

- Метрики с меткой `tenant_id` и `region_id`.
- Дашборды per-tenant и platform-wide.
- Алерты на нарушение изоляции (попытка доступа к чужому tenant_id).
- Алерты на деградацию SLO тенанта.
- Аудит доступа к данным тенантов.
- Масштабирование до 100+ тенантов без взрыва кардинальности метрик.

## Решение

### Метки в Prometheus

Все метрики включают:
- `tenant_id` — UUID тенанта.
- `region_id` — регион.
- `service` — имя сервиса.
- `endpoint` — endpoint (для HTTP-метрик).

**Кардинальность:** 100 тенантов × 8 сервисов × 10 endpoints = 8000 серий — допустимо для Prometheus. При росте > 500 тенантов — агрегация (recording rules) и отдельные Prometheus per регион.

### Дашборды Grafana

| Дашборд | Назначение | Аудитория |
|---|---|---|
| **Platform Overview** | Здоровье платформы: все тенанты, регионы, SLO | SRE, Platform Admin |
| **Tenant Overview** | Метрики конкретного тенанта: RPS, latency, errors, SLO | Partner Admin, Platform Support |
| **Tenant Isolation** | Попытки нарушения изоляции, RLS violations | SRE, Security |
| **Onboarding Status** | Статус onboarding новых тенантов | Platform Admin |
| **IAM Audit** | Аутентификации, авторизации, неудачные попытки | Security, Platform Admin |
| **Cost per Tenant** | Ресурсы, потребляемые тенантом | Platform Admin, Finance |

### Метрики

| Метрика | Описание | Метки | Алерт |
|---|---|---|---|
| `http_requests_total` | HTTP-запросы | `tenant_id`, `service`, `endpoint`, `status` | 5xx > 1% |
| `http_request_duration_seconds` | Latency | `tenant_id`, `service`, `endpoint` | p99 > 500 мс |
| `tenant_rls_violations_total` | Попытки нарушения RLS | `tenant_id`, `service` | > 0 → P1 |
| `tenant_auth_failures_total` | Неудачные аутентификации | `tenant_id`, `reason` | > 10/мин → P2 |
| `tenant_onboarding_duration_seconds` | Время onboarding | `tenant_id`, `stage` | > 1 день → P2 |
| `tenant_resource_usage` | CPU, memory, storage per tenant | `tenant_id`, `resource` | > 80% → P3 |
| `tenant_slo_availability` | Доступность per tenant | `tenant_id` | < 99,9% → P2 |
| `tenant_data_access_total` | Доступ к данным (аудит) | `tenant_id`, `user_id`, `resource` | Аномалия → P2 |

### Алерты на нарушение изоляции

| Алерт | Условие | Уровень | Действие |
|---|---|---|---|
| **RLS violation** | `tenant_rls_violations_total > 0` | P1 | Немедленный алерт Security + SRE |
| **Cross-tenant access** | Запрос с `tenant_id` A к данным tenant_id B | P1 | Блокировка, аудит, алерт |
| **JWT tenant mismatch** | JWT `tenant_id` ≠ запрошенный `tenant_id` | P1 | Блокировка, алерт |
| **API key anomaly** | API key используется из нетипичного региона/IP | P2 | Алерт Security |
| **Bulk data export** | Массовый экспорт данных тенанта | P2 | Алерт Security |

### Аудит доступа к данным

- **Логи:** все запросы к API с `tenant_id`, `user_id`, `resource`, `action` → Loki.
- **Retention:** 1 год.
- **Анализ:** регулярный review аномалий (нетипичное время, объём, ресурсы).
- **SIEM:** интеграция с внешней SIEM для корреляции.

### Мониторинг onboarding

- **Статус:** метрика `tenant_onboarding_status{tenant_id, status}`.
- **Время этапов:** histogram `tenant_onboarding_duration_seconds{stage}`.
- **Алерты:** onboarding > 1 дня → P2; failed → P1.

### Мониторинг IAM

- **Аутентификации:** `keycloak_login_attempts_total{tenant_id, result}`.
- **Неудачные попытки:** > 10/мин → P2 (brute force).
- **MFA:** `keycloak_mfa_failures_total{tenant_id}`.
- **SSO:** `keycloak_sso_failures_total{tenant_id, idp}`.

### Мониторинг стоимости

- **Ресурсы per tenant:** CPU, memory, storage, network → Prometheus.
- **Cost allocation:** теги `tenant_id` в облачных ресурсах → billing reports.
- **Дашборд:** Cost per Tenant в Grafana.

### Масштабирование

- **Prometheus:** федерация по регионам (один Prometheus per регион + global Prometheus).
- **Recording rules:** агрегация метрик per tenant для снижения кардинальности.
- **Thanos/VictoriaMetrics:** долгосрочное хранение метрик (> 30 дней).

## Альтернативы

- **Отдельный Prometheus per tenant** — отклонено: 100+ Prometheus, операционная сложность.
- **Без метки tenant_id** — отклонено: невозможно мониторить per-tenant SLO.
- **Только логи без метрик** — отклонено: нет алертов в реальном времени.

## Компромиссы и риски

- **Кардинальность метрик** растёт с числом тенантов. Митигация: recording rules, федерация, лимиты.
- **Метка tenant_id** в каждой метрике увеличивает объём хранения. Митигация: retention 30 дней, Thanos для долгосрочного.
- **Алерты на RLS violations** могут быть шумными при ошибках в middleware. Митигация: тесты, canary.
- **Риск:** пропуск нарушения изоляции → утечка данных. Митигация: многослойный мониторинг (RLS, JWT, API Gateway, аудит).
- **Риск:** стоимость мониторинга растёт линейно с тенантами. Митигация: sampling, агрегация, отдельные Prometheus per регион.

## Последствия

- Все метрики включают `tenant_id` и `region_id`.
- Grafana-дашборды: Platform Overview, Tenant Overview, Isolation, Onboarding, IAM Audit, Cost.
- Алерты на RLS violations, cross-tenant access, JWT mismatch — P1.
- Аудит доступа — в Loki с retention 1 год.
- Мониторинг onboarding — статус и время этапов.
- Cost per Tenant — дашборд для Finance.
