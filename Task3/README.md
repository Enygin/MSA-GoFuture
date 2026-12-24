# Task3. Глобальное развёртывание GoFuture

## Суть решения

Глобальное развёртывание строится на **active-active** топологии в **четырёх регионах**: Россия (`ru-central1`), Казахстан (`kz1`), Юго-Восточная Азия (Сингапур, `sg1`) и Южная Америка (Бразилия, `br1`). Выбор регионов обусловлен: (1) существующей инфраструктурой Yandex Cloud в РФ и Казахстане; (2) близостью к пользователям ЮВА и Южной Америки; (3) требованиями локализации данных.

Репликация данных — **semi-sync в пределах региона** для критических доменов (Payments, Booking) и **асинхронная межрегиональная** через Debezium CDC + Kafka MirrorMaker. RPO < 1 минута для критических доменов.

Геомаршрутизация — **Global Load Balancer (anycast IP)** с latency-based routing, **latency-based DNS** как fallback и **Yandex Cloud Router** (BGP) для РФ/Казахстана.

Failover — **автоматический**: health checks → DNS/LB переключение → promotion реплики. RTO < 5 минут для critical path, RPO < 1 минута.

Безопасность: **WAF (Yandex Smart Web Security / AWS WAF)**, **DDoS Protection**, **Security Groups**, **NGFW VM** для DPI и IDS/IPS.

## Выделение красным цветом

По условию задания красным цветом на C2-диаграмме выделены **изменения, связанные с внедрением инструментов защиты** (WAF, Firewall и аналогичных):

- **WAF (Global)** — Yandex Smart Web Security / AWS WAF.
- **DDoS Protection** — Yandex DDoS / AWS Shield.
- **Security Groups** — в каждом из 4 регионов.
- **NGFW VM** — в каждом из 4 регионов.
- **Связи**, проходящие через эти инструменты: `Global LB → WAF → DDoS → API Gateway → Security Groups → NGFW → сервисы`.

**Не выделены красным** (изменения ландшафта, но не инструменты защиты): Global Load Balancer, Latency-based DNS, Kafka MirrorMaker, Debezium CDC. Они также являются новыми элементами глобального развёртывания, но не относятся к инструментам защиты.

Технически выделение реализовано через PlantUML-теги `AddElementTag("security", ...)` и `AddRelTag("security", ...)` с красной обводкой (`#B00000`), светло-розовым фоном (`#FFE0E0`) и красным текстом.

## Геомаршрутизация

```mermaid
flowchart LR
    U["Пользователь"] --> ANY["Anycast IP<br/>(Global LB)"]
    ANY -->|"latency-based"| R1["Ближайший<br/>здоровый регион"]
    ANY -.->|"fallback"| DNS["Latency-based DNS<br/>(TTL 30s)"]
    DNS --> R2["Регион с минимальной<br/>latency"]
    R1 --> TR["Tenant routing<br/>(X-Tenant-ID)"]
    TR --> S["Сервисы региона"]
```

## Артефакты

| Артефакт | Что содержит |
|---|---|
| [ADR-012](adr/ADR-012-region-selection.md) | Выбор 4 регионов с обоснованием: Россия, Казахстан, Сингапур, Бразилия |
| [ADR-013](adr/ADR-013-data-replication.md) | Схема репликации данных: semi-sync внутри региона, Debezium CDC + MirrorMaker между регионами, разрешение конфликтов |
| [ADR-014](adr/ADR-014-geo-routing.md) | Геомаршрутизация: Global LB (anycast IP), latency-based DNS, Yandex Cloud Router (BGP), tenant routing |
| [ADR-015](adr/ADR-015-failover.md) | План failover: точки отказа, таблица сценариев, механизмы переключения, предотвращение каскадных отказов |
| [ADR-016](adr/ADR-016-compliance.md) | Стратегия комплаенса (дополнительное задание): 152-ФЗ, PDPA, LGPD, локализация, SCCs/BCRs |
| [ADR-017](adr/ADR-017-security-tools.md) | Инструменты защиты (WAF, DDoS, Security Groups, NGFW) и текстовое обоснование к схеме C2 |
| [c2-global-deployment.puml](diagrams/c2-global-deployment.puml) | C2-диаграмма глобального развёртывания; инструменты защиты и их связи выделены красным |
| [failover-diagram.puml](diagrams/failover-diagram.puml) | Диаграмма failover в нотации C4 с точками отказа и механизмами переключения |

## Ключевые метрики

- **Доступность:** 99,99% для критических сервисов.
- **RTO:** < 5 минут для critical path, < 1 минута при отказе региона (Global LB health check).
- **RPO:** < 1 минута для Payments/Booking (semi-sync), < 5 минут для остальных доменов.
- **Latency:** < 100 мс для пользователей каждого региона (anycast + latency-based routing).
- **Регионы:** 4 (`ru-central1`, `kz1`, `sg1`, `br1`).
