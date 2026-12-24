# ADR-008: Потребители событий — Kafka Streams vs Flink

- **Статус:** Accepted
- **Дата:** 2026-12-18
- **Автор:** Архитектурный комитет GoFuture
- **Связанные ADR:** ADR-007, ADR-009, ADR-010
- **Связанные артефакты:** [c2-event-platform.puml](../diagrams/c2-event-platform.puml)

## Контекст

События из Kafka должны обрабатываться в реальном времени: динамическое ценообразование (SurgeUpdated), «умное» перераспределение водителей (DriverRebalanced), агрегация аналитики. Монолит использует Celery для фоновых задач, но для потоковой обработки с состоянием (stateful) и оконными агрегациями требуется специализированный движок.

## Требования

- Обработка 500k событий/сек в пике.
- Stateful-обработка: оконные агрегации, join потоков, обновление состояния по ключу.
- Exactly-once семантика.
- Горизонтальное масштабирование.
- Интеграция с существующим стеком (Prometheus, Grafana, Loki).

## Решение

**Гибридный подход:** Kafka Streams для stateless/лёгких stateful-трансформаций; Flink для тяжёлой stateful-обработки.

### Kafka Streams (stateless + лёгкий stateful)

| Сценарий | Обоснование |
|---|---|
| Маршрутизация событий (fan-out в `analytics.events`) | Простая трансформация, нет состояния |
| Фильтрация и обогащение (добавление `tenant_id` из заголовка) | Stateless |
| Лёгкие оконные агрегации (count по региону за 1 минуту) | Встроенное состояние RocksDB, не требует отдельного кластера |
| Exactly-once | Встроенная поддержка через транзакции Kafka |

**Почему Kafka Streams:** работает как библиотека внутри сервиса (нет отдельного кластера), использует те же партиции и exactly-once, что и Kafka. Идеально для stateless-потоков и лёгких агрегаций.

### Apache Flink (тяжёлый stateful)

| Сценарий | Обоснование |
|---|---|
| Динамическое ценообразование (SurgeUpdated) | Требует оконных агрегаций по зонам, join с историей, сложные вычисления |
| «Умное» перераспределение водителей (DriverRebalanced) | Требует stateful-анализа «горячих зон», join потоков `DriverLocationUpdated` и `BookingCreated` |
| Fraud-скоринг в реальном времени | Требует join транзакций с историей, ML-инференс |
| Аналитические агрегации (500M событий) | Тяжёлые оконные операции, batch + streaming unified |

**Почему Flink:** поддерживает exactly-once с checkpointing, сложные оконные операции (event-time, tumbling/sliding), управляемое состояние (RocksDB), интеграцию с ClickHouse для аналитики. Kafka Streams не справляется с тяжёлыми stateful-нагрузками при 500k/сек.

### Архитектура обработки

```mermaid
flowchart LR
    K1[Kafka Topics] --> KS[Kafka Streams<br/>stateless/light]
    KS --> K2[Kafka Topics<br/>enriched]
    K2 --> F[Flink Jobs<br/>stateful]
    F --> K3[Kafka Topics<br/>results]
    F --> CH[(ClickHouse)]
    K3 --> C[Consumers<br/>Booking, Pricing,<br/>Geography, Analytics]
```

### Exactly-once в обоих движках

- **Kafka Streams:** `processing.guarantee=exactly_once_v2`, транзакционный продюсер, `read_committed` consumer.
- **Flink:** checkpointing с `EXACTLY_ONCE` mode, Kafka consumer с `read_committed`, транзакционный продюсер (двухфазный коммит с Kafka).

## Альтернативы

- Только Kafka Streams — отклонено: не справляется с тяжёлыми stateful-нагрузками (500k/сек, сложные окна).
- Только Flink — отклонено: избыточная сложность для stateless-трансформаций; Kafka Streams проще в эксплуатации.
- Spark Streaming — отклонено: микро-батчи дают latency > 1 сек, не подходит для реального времени.
- Celery + RabbitMQ — отклонено: не поддерживает exactly-once и партиционирование по регионам.

## Компромиссы и риски

- Два движка увеличивают операционную сложность — митигация: платформенная команда поддерживает оба, шаблоны деплоя.
- Flink требует отдельного кластера (JobManager/TaskManager) — дополнительные ресурсы.
- Kafka Streams работает внутри сервисов — требует, чтобы сервисы были Kafka-aware.
- Риск: рассинхронизация exactly-once между Kafka Streams и Flink — митигация: оба используют `read_committed` и транзакционные продюсеры; мониторинг checkpoint duration.

## Последствия

- Kafka Streams — для stateless/light-трансформаций внутри сервисов.
- Flink — для тяжёлой stateful-обработки (Pricing, Geography, Fraud).
- Оба движка обязаны использовать exactly-once и `read_committed`.
