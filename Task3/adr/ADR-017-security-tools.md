# ADR-017: Инструменты защиты (WAF, Firewall) и обоснование

- **Статус:** Accepted
- **Дата:** 2026-12-20
- **Автор:** Архитектурный комитет GoFuture
- **Связанные ADR:** ADR-012, ADR-014, ADR-015
- **Связанные артефакты:** [c2-global-deployment.puml](../diagrams/c2-global-deployment.puml)

## Контекст

Глобальное развёртывание в 4 регионах увеличивает attack surface. Требуется защита от: (1) DDoS; (2) web-атак (SQL injection, XSS); (3) несанкционированного доступа к сети; (4) утечек данных. Yandex Cloud предоставляет WAF (Smart Web Security), Security Groups, NGFW VM, DDoS Protection [citation:10][citation:16]. Для AWS/GCP требуются аналоги.

## Требования

- Защита от DDoS (L4 и L7).
- WAF для HTTP/HTTPS трафика.
- Сетевая изоляция (Security Groups, NGFW).
- Мониторинг и логирование security-событий.
- Соответствие regulatory требованиям.

## Решение

### Инструменты защиты по регионам

| Регион | WAF | DDoS Protection | Firewall | NGFW |
|---|---|---|---|---|
| **Россия (`ru-central1`)** | Yandex Smart Web Security | Yandex DDoS Protection (L4) | Security Groups | NGFW VM (Check Point/UserGate) [citation:10] |
| **Казахстан (`kz1`)** | Yandex Smart Web Security | Yandex DDoS Protection | Security Groups | NGFW VM |
| **Сингапур (`sg1`)** | AWS WAF / GCP Cloud Armor | AWS Shield / GCP Cloud Armor | Security Groups | NGFW VM |
| **Бразилия (`br1`)** | AWS WAF / GCP Cloud Armor | AWS Shield / GCP Cloud Armor | Security Groups | NGFW VM |

### WAF (Web Application Firewall)

**Yandex Smart Web Security (Россия, Казахстан):**
- Анализ входящих HTTP-запросов по предварительно настроенным правилам [citation:16].
- Защита от OWASP Top 10 (SQL injection, XSS, CSRF).
- Rate limiting по IP, tenant, endpoint.
- Интеграция с Security Profile.

**AWS WAF / GCP Cloud Armor (ЮВА, Южная Америка):**
- Аналогичные правила OWASP.
- Rate limiting, geo-blocking (при необходимости).
- Интеграция с Global LB.

**Размещение:** WAF перед API Gateway в каждом регионе.

### DDoS Protection

- **L4 DDoS:** Yandex DDoS Protection / AWS Shield Standard / GCP Cloud Armor [citation:16].
- **L7 DDoS:** Smart Web Security / AWS WAF rate limiting.
- **Anycast IP:** распределение трафика по PoP, поглощение атак.

### Сетевая изоляция

**Security Groups:**
- Каждый сервис в своей Security Group.
- Правила: allow only necessary traffic (HTTP/HTTPS, Kafka, DB).
- Default deny для входящего трафика [citation:10].

**NGFW VM:**
- Для глубокой инспекции трафика (DPI), детекции вторжений (IDS/IPS).
- Размещение: между Global LB и API Gateway.
- Active-passive для отказоустойчивости [citation:10].

**VPC Isolation:**
- Каждый регион в отдельном VPC.
- Cross-region трафик — только через Global LB и Kafka MirrorMaker.
- Private subnets для БД, Kafka, внутренних сервисов.

### Мониторинг безопасности

- **Логи:** WAF, Security Groups, NGFW → Loki.
- **Метрики:** blocked requests, rate limit hits, DDoS attacks → Prometheus.
- **Алерты:** аномальный трафик, повторяющиеся атаки → Alertmanager.
- **SIEM:** интеграция с внешней SIEM для корреляции событий.

### Обоснование выбора

- **Yandex Smart Web Security** — нативный WAF для Yandex Cloud, интеграция с Security Profile, минимальная latency [citation:16].
- **Security Groups** — встроенная сетевая изоляция, stateful firewall, автоматическая проверка [citation:10].
- **NGFW VM** — требуется для DPI и IDS/IPS, которые не покрываются Security Groups [citation:10].
- **DDoS Protection** — обязательна для anycast IP, защита от volumetric attacks [citation:16].

## Альтернативы

- Только Security Groups без WAF — отклонено: не защищает от L7-атак.
- Только WAF без NGFW — отклонено: не покрывает DPI и IDS/IPS.
- Сторонние WAF (Cloudflare) — отклонено: дополнительная latency, стоимость, интеграция.

## Компромиссы и риски

- **WAF** добавляет latency (~5–10 мс) — митигация: кеширование правил, размещение рядом с API Gateway.
- **NGFW VM** — дополнительная стоимость и сложность — митигация: active-passive, только для critical traffic.
- **Security Groups** требуют дисциплины: default deny может блокировать легитимный трафик — митигация: IaC (Terraform), review правил.
- **Риск:** ложные срабатывания WAF — митигация: мониторинг, tuning правил, whitelist.

## Последствия

- WAF — перед API Gateway в каждом регионе.
- Security Groups — на каждом сервисе.
- NGFW VM — между Global LB и API Gateway.
- DDoS Protection — на anycast IP.
- Мониторинг безопасности — в Loki/Prometheus/Alertmanager.

## Обоснование к схеме C2

На диаграмме [c2-global-deployment.puml](../diagrams/c2-global-deployment.puml) красным цветом выделены изменения, связанные с внедрением инструментов защиты:

1. **WAF (Global)** — Yandex Smart Web Security / AWS WAF. Размещён перед DDoS Protection и API Gateway. Обоснование: защита L7 (OWASP Top 10), rate limiting, минимальная latency (~5–10 мс) за счёт нативной интеграции с Yandex Cloud.

2. **DDoS Protection** — Yandex DDoS / AWS Shield. Размещён после WAF, перед API Gateway. Обоснование: защита L4, anycast IP поглощает volumetric attacks, обязателен для anycast-архитектуры.

3. **Security Groups** — в каждом регионе. Обоснование: stateful firewall, default deny, изоляция сервисов, встроенная проверка конфигурации. Применяется к каждому сервису (Booking, Payments, Driver, Pricing, Geography, Fraud, Notification, Analytics).

4. **NGFW VM** — в каждом регионе, между Security Groups и сервисами. Обоснование: DPI и IDS/IPS, которые не покрываются Security Groups. Active-passive для отказоустойчивости.

5. **Красные связи** — трафик пользователей проходит через WAF → DDoS → API Gateway → Security Groups → NGFW → сервисы. Это ensures, что каждый запрос проходит многоуровневую защиту.

**Не выделены красным** (изменения ландшафта, не инструменты защиты): Global Load Balancer, Latency-based DNS, Kafka MirrorMaker, Debezium CDC. Они также являются новыми элементами глобального развёртывания, но не относятся к инструментам защиты.