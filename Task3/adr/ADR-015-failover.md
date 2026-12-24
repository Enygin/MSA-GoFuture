# ADR-015: План аварийного переключения (failover)

- **Статус:** Accepted
- **Дата:** 2026-12-20
- **Автор:** Архитектурный комитет GoFuture
- **Связанные ADR:** ADR-012, ADR-013, ADR-014
- **Связанные артефакты:** [failover-diagram.puml](../diagrams/failover-diagram.puml)

## Контекст

Active-active в 4 регионах требует плана failover при отказе региона. Отказ может быть: (1) полный (дата-центр недоступен); (2) частичный (деградация БД, Kafka, сети); (3) каскадный (отказ одного региона перегружает другие). Требуется RTO < 5 минут и RPO < 1 минута для критических доменов.

## Требования

- RTO < 5 минут для critical path.
- RPO < 1 минута для Payments/Booking.
- Автоматическое переключение без ручного вмешательства.
- Предотвращение каскадных отказов.
- Тестируемость failover.

## Решение

### Точки отказа

| Точка отказа | Влияние | Механизм переключения | RTO |
|---|---|---|---|
| **Регион целиком** | Все сервисы недоступны | Global LB health check → DNS/LB переключение | < 1 мин |
| **БД (master)** | Записи недоступны | Semi-sync failover на реплику в другой AZ | < 1 мин |
| **Kafka broker** | Продюсеры/потребители деградируют | Репликация partition leader → другой broker | < 30 сек |
| **Kafka кластер** | События не доставляются | MirrorMaker переключение на другой регион | < 5 мин |
| **API Gateway** | Клиенты не могут подключиться | Global LB → другой регион | < 1 мин |
| **Сеть (Cloud Interconnect)** | Cross-region трафик недоступен | BGP failover на резервное соединение  | < 30 сек |
| **Debezium CDC** | Репликация lag растёт | Автоматический restart, алерт | < 5 мин |

### Сценарии failover

| Сценарий | Триггер | Действие | RTO | RPO |
|---|---|---|---|---|
| **Отказ региона (полный)** | Health check fail (3×) | Global LB исключает регион; трафик → ближайший здоровый | < 1 мин | < 1 мин |
| **Отказ БД master** | PostgreSQL/MySQL failover | Yandex Managed DB автоматически promotes реплику [citation:9] | < 1 мин | < 1 мин |
| **Отказ Kafka broker** | Broker недоступен | Partition leader election | < 30 сек | 0 |
| **Отказ Kafka кластера** | Все brokers недоступны | MirrorMaker → другой регион; продюсеры переключаются | < 5 мин | < 5 мин |
| **Деградация БД (latency > 1 сек)** | Мониторинг latency | Read traffic → реплики; write traffic → другой регион (если возможно) | < 2 мин | < 1 мин |
| **Каскадный отказ** | Регион A недоступен → регион B перегружен | Автоскейлинг региона B; rate limiting; приоритизация critical traffic | < 10 мин | < 1 мин |
| **Отказ сети (Interconnect)** | BGP session down | LPM failover на резервное соединение  | < 30 сек | 0 |

### Механизм переключения

**Уровень 1: Global LB health checks**
- Проверка `/health` каждые 10 сек.
- 3 fail → регион исключается из rotation.
- Трафик перенаправляется в ближайший здоровый регион.

**Уровень 2: DNS failover**
- Если Global LB недоступен, DNS возвращает IP здорового региона.
- TTL = 30 сек.

**Уровень 3: Application-level failover**
- API Gateway читает `X-Region` header; если регион недоступен — retry в另一个 регион.
- Circuit breaker на каждом сервисе.

**Уровень 4: Data-level failover**
- Semi-sync БД: автоматический failover на реплику.
- Kafka: partition leader election.
- Debezium: автоматический restart с checkpoint.

### Предотвращение каскадных отказов

- **Rate limiting** в Global LB: ограничение трафика на регион при перегрузке.
- **Circuit breaker** между сервисами: предотвращение retry storm.
- **Bulkhead:** изоляция пулов соединений по регионам.
- **Auto-scaling:** регион B автоматически масштабируется при перетоке трафика из A.
- **Приоритизация:** critical traffic (Booking, Payments) обрабатывается в первую очередь.

### Тестирование failover

- **Chaos Engineering:** регулярное отключение региона в staging.
- **Game Days:** ежеквартальное тестирование сценариев.
- **Canary failover:** постепенное переключение 1% трафика.

## Альтернативы

- Ручной failover — отклонено: RTO минуты, не соответствует 99,99%.
- Active-passive с hot standby — отклонено: RTO > 5 мин, не использует capacity.
- Без circuit breaker — отклонено: каскадные отказы.

## Компромиссы и риски

- **Автоматический failover** может сработать ложно (transient network issue) — митигация: 3 consecutive fail, health check timeout 5 сек.
- **Каскадный отказ** при перетоке трафика — митигация: auto-scaling, rate limiting, приоритизация.
- **RPO < 1 мин** требует semi-sync репликации, что добавляет latency — митигация: только для critical domains.
- **Риск:** Debezium lag > RPO при пиковой нагрузке — митигация: мониторинг, алерты, увеличение capacity.

## Последствия

- Global LB health checks — обязательны.
- Circuit breaker — в каждом сервисе.
- Chaos Engineering — регулярная практика.
- Runbook для каждого сценария failover.
