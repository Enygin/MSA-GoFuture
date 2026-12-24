# ADR-019: Механизмы обеспечения качества данных

- **Статус:** Accepted
- **Дата:** 2026-12-22
- **Автор:** Архитектурный комитет GoFuture
- **Связанные ADR:** ADR-018, ADR-010 (Reliable Delivery), ADR-011 (Monitoring)
- **Связанные артефакты:** [c4-data-pipeline.puml](../diagrams/c4-data-pipeline.puml)

## Контекст

ML-модели динамического ценообразования, прогнозирования спроса и обнаружения мошенничества критически зависят от качества данных. Плохие данные → неверные цены → потеря выручки; пропущенные мошенничества → финансовые потери; drift в данных → деградация моделей. Требуется многослойная защита качества данных на всех этапах пайплайна (Task4, ADR-018).

## Требования

- Валидация данных на входе (schema, completeness).
- Обнаружение аномалий и drift в потоке.
- Контроль согласованности между источником и хранилищем.
- Мониторинг качества фичей для ML.
- Алерты при деградации качества.
- Аудит и воспроизводимость.

## Решение

### Четырёхслойная защита качества данных

**Слой 1: Schema Validation (на входе в Kafka)**

- **Schema Registry (Confluent/Apicurio):** все события регистрируются с Avro/Protobuf-схемой (из Task2).
- **JSON Schema / Avro validation:** продюсеры валидируют события перед публикацией; невалидные события → DLQ.
- **Strict vs Lenient:** критические события (PaymentAuthorized, BookingCreated) — strict (fail on invalid); некритические (DriverLocationUpdated) — lenient (warn and continue) [citation:2].
- **Schema evolution:** backward-compatible изменения; breaking changes → новая версия события.

**Слой 2: Потоковая валидация (Flink)**

Flink jobs выполняют проверки в реальном времени:

| Измерение | Проверка | Пример |
|---|---|---|
| **Completeness** | Null fraction по ключевым полям | `booking_id` not null; `passenger_id` not null |
| **Freshness** | Max age события | `DriverLocationUpdated` < 30 сек |
| **Accuracy** | Range checks, regex, enum | `fare` > 0; `currency` in [RUB, USD, SGD, BRL] |
| **Consistency** | Cross-field checks | `RideCompleted.duration` > 0; `PaymentAuthorized.amount` = `RideCompleted.fare` |
| **Uniqueness** | Duplicate detection | `event_id` unique в окне 5 мин |

**Реализация:**
- Flink stateful operators с окнами (tumbling/sliding).
- При нарушении: событие → DLQ с reason code; метрика → Prometheus.
- Валидные события → обогащение → ClickHouse/S3.

**Слой 3: Aggregate Canary (между источником и хранилищем)**

Проверки согласованности между Kafka/источником и ClickHouse/S3:

| Проверка | Сигнал | Что ловит |
|---|---|---|
| **Row delta** | Source vs target row count (windowed) | Потерянные строки, stalled backfill [citation:4] |
| **Freshness** | Source vs target max(timestamp) lag | Replication lag, dead consumer [citation:4] |
| **Null rate** | Source vs target null fraction per column | Schema drift NULL corruption [citation:4] |
| **Schema drift** | Column set + coarse types | Added/missing columns, type changes [citation:4] |
| **Sampled checksum** | Row contents on sampled key set | Value-level corruption, lossy casts [citation:4] |

**Реализация:** CDCanary или собственный job на Flink/Python, запуск каждые 5 минут. При расхождении → алерт P2.

**Слой 4: ML Drift Monitoring**

Мониторинг распределений фичей и предсказаний:

| Метрика | Метод | Алерт |
|---|---|---|
| **Feature drift** | KS test, PSI (Population Stability Index) | PSI > 0.2 |
| **Prediction drift** | Сравнение распределения предсказаний с baseline | KS p-value < 0.01 |
| **Model performance** | MAE/RMSE для pricing, precision/recall для fraud | Деградация > 10% |
| **Data freshness для ML** | Max age фичей в Feature Store | > 5 мин для real-time фичей |

**Реализация:** Evidently AI / собственные скрипты, интеграция с MLflow.

### Метрики качества данных (Prometheus)

| Метрика | Описание | Алерт |
|---|---|---|
| `dq_validation_failed_total` | Количество невалидных событий | > 0.1% от общего потока |
| `dq_dlq_messages_total` | Сообщения в DLQ | > 0 |
| `dq_freshness_lag_seconds` | Lag между событием и записью в хранилище | > 60 сек |
| `dq_null_rate` | Доля null в ключевых полях | > 1% |
| `dq_schema_drift_count` | Количество schema drift инцидентов | > 0 |
| `dq_canary_row_delta` | Расхождение row count source vs target | > 0.01% |
| `dq_feature_drift_psi` | PSI для ключевых фичей | > 0.2 |
| `dq_model_performance_delta` | Деградация метрик модели | > 10% |

### Алертинг

| Уровень | Условие | Действие |
|---|---|---|
| **P1** | `dq_validation_failed_total` > 1% или `dq_canary_row_delta` > 0.1% | Немедленный алерт SRE + Data-команда |
| **P2** | `dq_dlq_messages_total` > 0 или `dq_freshness_lag_seconds` > 60 | Алерт Data-команде, разбор в течение часа |
| **P3** | `dq_feature_drift_psi` > 0.2 или `dq_model_performance_delta` > 10% | Алерт ML-команде, переобучение модели |

### Аудит и воспроизводимость

- **S3/Data Lake:** сырые события с retention 90 дней для replay и аудита.
- **Event sourcing:** все изменения состояния (Booking, Payments) — в Kafka с retention 30 дней.
- **Lineage:** отслеживание происхождения данных от микросервиса до BI-дашборда (DataLens lineage + ClickHouse query log).
- **Версионирование схем:** Schema Registry хранит все версии; можно воспроизвести обработку с любой версией.

### Инструменты

| Инструмент | Назначение | Интеграция |
|---|---|---|
| **Schema Registry** | Валидация схем на входе | Kafka Producer/Consumer |
| **Apache Flink** | Потоковая валидация, обогащение | Kafka → ClickHouse/S3 |
| **CDCanary** | Aggregate canary проверки | Source ↔ Target (PostgreSQL/ClickHouse) [citation:4] |
| **Great Expectations** | Валидация batch-данных (S3, ClickHouse) | Периодические проверки [citation:3][citation:15] |
| **Evidently AI** | ML drift monitoring | Feature Store, MLflow |
| **Prometheus** | Сбор метрик качества | Flink, CDCanary, Evidently |
| **Alertmanager** | Алерты | Prometheus rules |
| **Loki** | Логи валидации | Flink, CDCanary |

## Альтернативы

- Только schema validation — отклонено: не ловит семантические ошибки (range, consistency).
- Только batch-проверки (Great Expectations раз в час) — отклонено: не соответствует real-time требованиям для pricing/fraud.
- Только canary-проверки — отклонено: не ловит ошибки на уровне отдельных событий.
- Без ML drift monitoring — отклонено: деградация моделей останется незамеченной.

## Компромиссы и риски

- **Четыре слоя** увеличивают сложность и latency (~10–20 мс на валидацию в Flink). Митигация: валидация параллельно с обработкой, не блокирует основной поток.
- **DLQ** требует ручного разбора. Митигация: автоматический replay для известных ошибок, дашборд для разбора.
- **Canary проверки** могут давать false positive при пиковых нагрузках. Митигация: динамические threshold, алерты по тренду.
- **ML drift** требует baseline и периодического пересмотра. Митигация: автоматическое обновление baseline при переобучении.
- **Риск:** schema drift в Kafka → каскадные ошибки в Flink. Митигация: Schema Registry + CI/CD gate на breaking changes.

## Последствия

- Schema Registry — обязательный компонент (уже в Task2).
- Flink jobs включают валидацию как first-class операцию.
- CDCanary / aggregate checks — регулярная практика (каждые 5 минут).
- Great Expectations — для batch-проверок S3/ClickHouse.
- Evidently AI — для ML drift monitoring.
- Prometheus + Alertmanager — единая точка алертинга по качеству данных.
