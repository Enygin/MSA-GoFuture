# ADR-014: Механизм геомаршрутизации пользователей

- **Статус:** Accepted
- **Дата:** 2026-12-20
- **Автор:** Архитектурный комитет GoFuture
- **Связанные ADR:** ADR-012, ADR-013, ADR-015
- **Связанные артефакты:** [c2-global-deployment.puml](../diagrams/c2-global-deployment.puml)

## Контекст

Пользователи GoFuture находятся в России, Центральной Азии, ЮВА и Южной Америке. Требуется направлять каждого пользователя к ближайшему региону с низкой задержкой. Yandex Cloud предоставляет Cloud Router с BGP-анонсами и Global Load Balancer . Для ЮВА и Южной Америки (AWS/GCP) требуется аналогичный механизм.

## Требования

- Направление пользователя к ближайшему региону по latency.
- Failover при отказе региона (ADR-015).
- Поддержка anycast IP для минимизации latency.
- Tenant routing для мультитенантности.
- Минимизация стоимости (избегать unnecessary cross-region traffic).

## Решение

### Компоненты геомаршрутизации

| Компонент | Провайдер | Назначение |
|---|---|---|
| **Global Load Balancer (anycast IP)** | Yandex Cloud / AWS Global Accelerator / GCP Global LB | Единая точка входа, маршрутизация по latency |
| **DNS с latency-based routing** | Yandex Cloud DNS / Route 53 / Cloud DNS | Резервный механизм маршрутизации |
| **Yandex Cloud Router** | Yandex Cloud | BGP-анонсы, приоритизация трафика  |
| **Health checks** | Global LB | Проверка доступности региона |
| **Tenant routing** | API Gateway | Маршрутизация по `X-Tenant-ID` |

### Схема маршрутизации

**Уровень 1: Anycast IP (Global LB)**
- Единый anycast IP для всех регионов.
- Пользователь подключается к ближайшему PoP (Point of Presence) провайдера.
- Global LB направляет запрос в ближайший здоровый регион.

**Уровень 2: Latency-based DNS**
- Если anycast недоступен, DNS возвращает IP региона с минимальной latency.
- TTL = 30 секунд для быстрого failover.

**Уровень 3: Tenant routing**
- API Gateway читает `X-Tenant-ID` и направляет в регион, где тенант зарегистрирован (regulatory compliance).
- Если тенант не привязан к региону — latency-based routing.

### Yandex Cloud Router (для РФ и Казахстана)

- BGP-анонсы из каждого региона в Cloud Interconnect.
- **Longest Prefix Match (LPM)** для приоритизации трафика [citation:19].
- При отказе соединения трафик автоматически перемаршрутизируется через резервное соединение.

**Пример:**
- Регион `ru-central1` анонсирует `0.0.0.0/0` через точку присутствия M9.
- Регион `kz1` анонсирует `0.0.0.0/0` через точку присутствия NORD.
- LPM выбирает более специфичный маршрут; при отказе — переключение на резервный.

### Для ЮВА и Южной Америки (AWS/GCP)

- **AWS Global Accelerator:** anycast IP, latency-based routing, health checks.
- **GCP Global Load Balancer:** anycast IP, backend services в каждом регионе.
- **DNS failover:** Route 53 / Cloud DNS с health checks.

### Health checks

- **Interval:** 10 секунд.
- **Timeout:** 5 секунд.
- **Unhealthy threshold:** 3 последовательных fail.
- **Healthy threshold:** 2 последовательных success.
- **Path:** `/health` (лёгкий endpoint, проверяет БД и Kafka).

## Альтернативы

- Только DNS-based routing — отклонено: TTL DNS (30–60 сек) даёт RTO минуты, не соответствует 99,99%.
- Только anycast без health checks — отклонено: не检测 региональные сбои.
- География-based routing (по стране) — отклонено: latency-based точнее для пользователей на границах регионов.

## Компромиссы и риски

- **Anycast IP** может направлять пользователя в регион с худшей latency при перегрузке PoP. Митигация: latency-based DNS как fallback.
- **Health checks** добавляют нагрузку на регион. Митигация: лёгкий `/health`, кеширование.
- **Tenant routing** требует хранения маппинга tenant → region. Митигация: централизованный реестр в Global LB.
- **Риск:** DNS TTL 30 сек может быть слишком долгим при failover. Митигация: anycast даёт секундный failover, DNS — резерв.

## Последствия

- Global LB — обязательный компонент для каждого региона.
- Health checks — на каждом регионе.
- Tenant routing — в API Gateway.
- Yandex Cloud Router — для РФ/Казахстана; AWS/GCP Global LB — для ЮВА/Южной Америки.
