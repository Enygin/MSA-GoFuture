# ADR-018: Архитектура пайплайна данных для ML и BI

- **Статус:** Accepted
- **Дата:** 2026-12-22
- **Автор:** Архитектурный комитет GoFuture
- **Связанные ADR:** ADR-007 (Event Model), ADR-008 (Stream Processing), ADR-011 (Monitoring)
- **Связанные артефакты:** [c4-data-pipeline.puml](../diagrams/c4-data-pipeline.puml)

## Контекст

GoFuture нужна единая платформа для сбора, обработки и анализа данных для ML-моделей динамического ценообразования, прогнозирования спроса и обнаружения мошенничества. Микросервисы (Booking, Driver, Pricing, Payments, Geography, Fraud, Notification, Analytics) генерируют события в Kafka (Task2). Требуется пайплайн, который доставляет данные в ML-платформу и BI-инструменты (DataLens) с гарантией качества и минимальной задержкой.

## Требования

- Сбор данных из всех 8 микросервисов.
- Интеграция с ML-платформой (feature store, обучение моделей).
- Интеграция с BI-инструментами (DataLens, дашборды).
- Потоковая обработка с задержкой < 1 минуты для ML-фичей.
- Обеспечение качества данных на всех этапах.
- Масштабирование до 500k событий/сек.

## Решение

### Архитектура пайплайна

**Слои:**

| Слой | Компонент | Назначение |
|---|---|---|
| **Ingestion** | Kafka (из Task2) | Единая шина событий; 8 топиков по доменам |
| **Validation & Enrichment** | Apache Flink | Потоковая валидация, обогащение, дедупликация, DLQ |
| **Storage (Hot)** | ClickHouse | Аналитическое хранилище для BI и быстрых запросов |
| **Storage (Cold)** | S3 / Data Lake | Сырые события для replay, аудита, обучения моделей |
| **Feature Store** | Feast / собственный | Онлайн- и офлайн-фичи для ML-моделей |
| **ML Platform** | MLflow / Kubeflow | Обучение моделей, версионирование, инференс |
| **BI** | DataLens | Дашборды, отчёты, ad-hoc анализ |

### Поток данных

```mermaid
flowchart TD
    MS["Микросервисы<br/>Booking, Driver, Pricing, Payments,<br/>Geography, Fraud, Notification, Analytics"]
    MS -->|Kafka Producer| K["Kafka Topics<br/>booking.events, driver.location,<br/>payment.events, pricing.events, fraud.events"]
    K -->|Flink Source| F["Flink Jobs<br/>валидация, обогащение,<br/>дедупликация, маршрутизация"]
    F -->|valid| CH[("ClickHouse<br/>агрегаты, витрины для BI")]
    F -->|valid| S3[("S3 / Data Lake<br/>сырые события")]
    F -->|invalid| DLQ["DLQ"]
    CH --> DL["DataLens<br/>BI-дашборды"]
    S3 --> FS["Feature Store<br/>ML-фичи"]
    CH --> FS
    FS --> ML["ML Platform<br/>обучение, инференс"]
```

### Интеграция с ML-платформой

**Feature Store:**
- **Онлайн-фичи:** Redis (low-latency < 10 мс) для инференса в реальном времени.
- **Офлайн-фичи:** ClickHouse / S3 для обучения моделей (batch).
- **Источники фичей:** события из Kafka, агрегаты из Flink, исторические данные из S3.

**ML-модели и их фичи:**

| Модель | Фичи | Источник | Частота обновления |
|---|---|---|---|
| **Динамическое ценообразование** | Спрос/предложение по зонам, история цен, погода, время | Flink (окна 1 мин) → Feature Store | Real-time |
| **Прогнозирование спроса** | История поездок, сезонность, события города | ClickHouse → Feature Store (batch) | Ежедневно |
| **Обнаружение мошенничества** | История транзакций, device fingerprint, паттерны | Flink (окна 5 мин) → Feature Store | Real-time |

**MLflow / Kubeflow:**
- Версионирование моделей, эксперименты, метрики.
- Интеграция с Feature Store для получения фичей при обучении и инференсе.

### Интеграция с BI

**DataLens:**
- Подключение к ClickHouse (прямой доступ).
- Дашборды: операционные метрики (поездки, выручка, водители), качество данных, ML-метрики.
- Ad-hoc анализ через SQL-запросы к ClickHouse.

**Витрины данных в ClickHouse:**

| Витрина | Назначение | Обновление |
|---|---|---|
| `rides_fact` | Факты поездок (booking_id, driver_id, fare, duration) | Real-time (Flink) |
| `driver_metrics` | Метрики водителей (online hours, earnings, rating) | Real-time (Flink) |
| `pricing_surge` | История surge-множителей | Real-time (Flink) |
| `fraud_alerts` | Алерты мошенничества | Real-time (Flink) |
| `data_quality_metrics` | Метрики качества данных | Real-time (Flink) |

### Масштабирование

- **Kafka:** 30 партиций на топик (3 региона × 10) — из Task2.
- **Flink:** параллелизм = количество партиций; checkpointing для exactly-once.
- **ClickHouse:** шардирование по `region_id`, репликация для отказоустойчивости.
- **Feature Store:** Redis Cluster для онлайн-фичей, ClickHouse для офлайн.

## Альтернативы

- Только batch-обработка (Spark) — отклонено: не соответствует требованию real-time для динамического ценообразования.
- Только Kafka → ClickHouse без Flink — отклонено: нет валидации и обогащения на лету.
- Единое хранилище (только ClickHouse) — отклонено: S3 нужен для replay, аудита и обучения моделей на сырых данных.

## Компромиссы и риски

- **Flink + ClickHouse + S3 + Feature Store** — четыре системы хранения/обработки. Митигация: платформенная команда, IaC, единые шаблоны деплоя.
- **Feature Store** — дополнительная сложность. Митигация: начать с Redis + ClickHouse, выделить Feast при росте числа моделей.
- **Real-time фичи** требуют exactly-once от Flink → Feature Store. Митигация: транзакционные продюсеры, идемпотентность.
- **Риск:** lag Flink → ClickHouse > 1 мин при пиковой нагрузке. Митигация: мониторинг lag, автоскейлинг Flink.

## Последствия

- Все микросервисы публикуют события в Kafka (уже в Task2).
- Flink jobs — обязательный компонент для валидации и обогащения.
- ClickHouse — основное хранилище для BI.
- S3 — холодное хранилище для сырых данных.
- Feature Store — интерфейс между данными и ML-моделями.
