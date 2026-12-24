# ADR-011: Подход к мониторингу и список метрик

- **Статус:** Accepted
- **Дата:** 2026-12-18
- **Автор:** Архитектурный комитет GoFuture
- **Связанные ADR:** ADR-007, ADR-008, ADR-010
- **Связанные артефакты:** [c2-event-platform.puml](../diagrams/c2-event-platform.puml)

## Контекст

Событийная платформа включает Kafka, Kafka Streams, Flink, Schema Registry, DLQ. Монолит уже использует Prometheus, Grafana, Loki, Alertmanager. Нужно расширить мониторинг на событийную платформу без замены существующего стека. Критичные метрики: lag потребителей, здоровье брокеров, throughput, ошибки доставки.

## Требования

- Мониторинг Kafka (брокеры, топики, партиции).
- Мониторинг потребителей (lag, throughput, ошибки).
- Мониторинг Flink (checkpoint duration, backpressure).
- Мониторинг Saga (завершённые/проваленные/компенсированные).
- Интеграция с существующими Prometheus/Grafana/Alertmanager.
- Распределённая трассировка (OpenTelemetry).

## Решение

### Инструменты мониторинга

| Инструмент | Назначение | Интеграция |
|---|---|---|
| **Prometheus** | Сбор метрик (уже в стеке) | Scrape JMX Exporter, Kafka Lag Exporter, Flink metrics |
| **Grafana** | Дашборды (уже в стеке) | Дашборды для Kafka, Flink, Saga |
| **Alertmanager** | Алерты (уже в стеке) | Правила для lag, ошибок, checkpoint |
| **Kafka JMX Exporter** | Метрики брокеров Kafka | Java agent на каждом брокере, Prometheus format |
| **Kafka Lag Exporter** | Lag потребителей по партициям | Отдельный сервис, Prometheus metrics |
| **Flink Metrics Reporter** | Метрики Flink (checkpoint, backpressure) | Prometheus reporter |
| **OpenTelemetry** | Распределённая трассировка | Instrumentation для продюсеров/потребителей |
| **Loki** | Логи (уже в стеке) | Логи Kafka Streams/Flink/Saga Coordinator |

### Список метрик

#### Kafka (брокеры)

| Метрика | Источник | Алерт |
|---|---|---|
| `kafka_server_BrokerTopicMetrics_MessagesInPerSec` | JMX Exporter | Throughput < baseline |
| `kafka_server_BrokerTopicMetrics_BytesInPerSec` | JMX Exporter | — |
| `kafka_server_BrokerTopicMetrics_BytesOutPerSec` | JMX Exporter | — |
| `kafka_server_ReplicaManager_UnderReplicatedPartitions` | JMX Exporter | > 0 в течение 5 мин |
| `kafka_server_BrokerTopicMetrics_FailedProduceRequestsPerSec` | JMX Exporter | > 0 |
| `kafka_server_BrokerTopicMetrics_FailedFetchRequestsPerSec` | JMX Exporter | > 0 |
| `kafka_server_ReplicaFetcherManager_MaxLag` | JMX Exporter | > 10000 |
| `kafka_controller_ControllerActiveCount` | JMX Exporter | != 1 |
| `kafka_server_BrokerTopicMetrics_BytesInPerSec` (per partition) | JMX Exporter | Перекос > 2x |

#### Kafka (потребители)

| Метрика | Источник | Алерт |
|---|---|---|
| `kafka_consumer_records_lag_max` | Kafka Lag Exporter | > 10000 в течение 5 мин |
| `kafka_consumer_records_consumed_rate` | Kafka Lag Exporter | < baseline |
| `kafka_consumer_commit_latency_avg` | JMX Exporter | > 1000 мс |
| `kafka_consumer_fetch_latency_avg` | JMX Exporter | > 500 мс |
| `kafka_consumer_records_lag` (per partition) | Kafka Lag Exporter | Перекос > 3x |

#### Kafka Streams

| Метрика | Источник | Алерт |
|---|---|---|
| `kafka_streams_thread_commit_total` | JMX Exporter | — |
| `kafka_streams_task_commit_total` | JMX Exporter | — |
| `kafka_streams_processor_node_process_rate` | JMX Exporter | < baseline |
| `kafka_streams_state_store_size` | JMX Exporter | > threshold |

#### Flink

| Метрика | Источник | Алерт |
|---|---|---|
| `flink_jobmanager_job_lastCheckpointDuration` | Flink Metrics Reporter | > 30 сек |
| `flink_jobmanager_job_numberOfFailedCheckpoints` | Flink Metrics Reporter | > 0 |
| `flink_taskmanager_job_task_backPressuredTimeMsPerSecond` | Flink Metrics Reporter | > 500 мс/сек |
| `flink_taskmanager_job_task_numRecordsInPerSecond` | Flink Metrics Reporter | < baseline |
| `flink_jobmanager_job_uptime` | Flink Metrics Reporter | < 5 мин (рестарт) |

#### Saga

| Метрика | Источник | Алерт |
|---|---|---|
| `saga_started_total` | Saga Coordinator (Prometheus) | — |
| `saga_completed_total` | Saga Coordinator | — |
| `saga_failed_total` | Saga Coordinator | > 0 |
| `saga_compensating_total` | Saga Coordinator | > 0 |
| `saga_duration_seconds` (histogram) | Saga Coordinator | p99 > 30 сек |
| `saga_step_duration_seconds` (histogram) | Saga Coordinator | p99 > 5 сек |
| `saga_state_size` | Saga Coordinator | > threshold |

#### DLQ

| Метрика | Источник | Алерт |
|---|---|---|
| `dlq_messages_total` | DLQ Consumer | > 0 |
| `dlq_messages_per_topic` | DLQ Consumer | > 0 |
| `dlq_oldest_message_age_seconds` | DLQ Consumer | > 3600 |

### Подход к мониторингу

1. **Сбор:** JMX Exporter на каждом брокере Kafka; Kafka Lag Exporter как отдельный сервис; Flink Metrics Reporter в Prometheus format; Saga Coordinator экспортирует метрики через Prometheus client.
2. **Хранение:** Prometheus (уже в стеке) с retention 30 дней; долгосрочное хранение — Thanos/VictoriaMetrics (опционально).
3. **Визуализация:** Grafana-дашборды:
   - **Kafka Overview:** throughput, under-replicated partitions, controller status.
   - **Consumer Lag:** lag по топикам/партициям, consumed rate.
   - **Flink Jobs:** checkpoint duration, backpressure, records in/out.
   - **Saga:** started/completed/failed/compensating, duration histogram.
   - **DLQ:** messages total, oldest message age.
4. **Алертинг:** Alertmanager с правилами:
   - `UnderReplicatedPartitions > 0` (5 мин) → P1.
   - `ConsumerLag > 10000` (5 мин) → P2.
   - `FailedCheckpoints > 0` → P1.
   - `SagaFailed > 0` → P2.
   - `DLQMessages > 0` → P2.
   - `Backpressure > 500 мс/сек` → P3.
5. **Трассировка:** OpenTelemetry instrumentation для продюсеров и потребителей; trace context в заголовках Kafka; экспорт в Jaeger/Tempo.
6. **Логи:** Kafka Streams/Flink/Saga Coordinator → Loki (уже в стеке).

### Обоснование выбора инструментов

- **Prometheus/Grafana/Alertmanager** уже используются в GoFuture — не нужно внедрять новый стек, команда SRE знакома с инструментами.
- **Kafka JMX Exporter** — стандартный способ экспорта JMX-метрик Kafka в Prometheus.
- **Kafka Lag Exporter** — специализированный инструмент для lag по партициям, который не требует JMX.
- **Flink Metrics Reporter** — встроенный механизм Flink для экспорта метрик в Prometheus.
- **OpenTelemetry** — стандарт для распределённой трассировки, поддерживается Kafka и Flink.
- **Loki** уже в стеке — логи событийной платформы идут туда же.

## Альтернативы

- Confluent Control Center — отклонено: платный, вендор-лок.
- Datadog/New Relic — отклонено: дополнительная стоимость, замена существующего стека.
- Только JMX без Lag Exporter — отклонено: JMX не даёт lag по партициям в удобном виде.
- Без OpenTelemetry — отклонено: распределённая трассировка критична для отладки Saga.

## Компромиссы и риски

- Prometheus scrape interval (15–30 сек) может пропускать кратковременные пики — митигация: histogram-метрики, recording rules.
- Kafka Lag Exporter требует дополнительных ресурсов — митигация: один экземпляр на регион.
- Flink Metrics Reporter добавляет нагрузку на JobManager — митигация: sampling, агрегация.
- OpenTelemetry добавляет overhead (~1–3%) — митигация: sampling для высокочастотных событий (DriverLocationUpdated).
- Риск: алерты на lag могут быть шумными при пиковых нагрузках — митигация: динамические threshold, алерты по тренду.

## Последствия

- Все компоненты событийной платформы экспортируют метрики в Prometheus.
- Grafana-дашборды обязательны для Kafka, Flink, Saga, DLQ.
- Alertmanager-правила настроены для P1–P3.
- OpenTelemetry — обязательная instrumentation для продюсеров/потребителей.
- Loki — единая точка для логов событийной платформы.
