# Task4. Платформа сбора, обработки и анализа данных для ML и BI

## Суть решения

Единая платформа данных строится на **Kafka** как шине событий (из Task2), **Flink** для потоковой валидации и обогащения, **ClickHouse** как аналитическом хранилище и **S3/Data Lake** для сырых данных. Пайплайн: микросервисы → Kafka → Flink (валидация + DLQ) → ClickHouse (BI) / Feature Store (ML) → BI-инструменты (DataLens) и ML-платформа.

Качество данных обеспечивается **четырёхслойной защитой**: (1) schema validation на входе (Schema Registry + JSON Schema); (2) потоковые проверки в Flink (completeness, freshness, accuracy, consistency); (3) aggregate canary-проверки между источником и хранилищем (row count, null rate, schema drift); (4) мониторинг drift для ML-моделей (сравнение распределений с baseline).

## Пайплайн данных

```mermaid
flowchart TD
    MS["8 микросервисов"] -->|"Kafka Producer"| K["Kafka Topics"]
    K -->|"Flink Source"| F["Flink:<br/>валидация, обогащение,<br/>дедупликация"]
    F -->|"valid"| CH[("ClickHouse<br/>BI-витрины")]
    F -->|"valid"| S3[("S3 / Data Lake<br/>сырые события")]
    F -->|"invalid"| DLQ["DLQ"]
    CH --> DL["DataLens"]
    S3 --> FS["Feature Store"]
    CH --> FS
    FS --> ML["ML Platform<br/>(MLflow)"]
    ML --> EV["Evidently AI<br/>(drift)"]
```

## Четыре слоя качества данных

```mermaid
flowchart LR
    S1["Слой 1<br/>Schema Validation<br/>(Schema Registry)"] --> S2["Слой 2<br/>Потоковая валидация<br/>(Flink)"]
    S2 --> S3["Слой 3<br/>Aggregate Canary<br/>(CDCanary)"]
    S3 --> S4["Слой 4<br/>ML Drift<br/>(Evidently AI)"]
    S4 --> A["Алерты<br/>P1–P3"]
```

## Артефакты

| Артефакт | Что содержит |
|---|---|
| [ADR-018](adr/ADR-018-data-pipeline.md) | Архитектура пайплайна данных: Kafka → Flink → ClickHouse/S3 → ML/BI |
| [ADR-019](adr/ADR-019-data-quality.md) | Механизмы обеспечения качества данных: 4 слоя защиты, метрики, алерты |
| [c4-data-pipeline.puml](diagrams/c4-data-pipeline.puml) | C4-диаграмма пайплайна данных с интеграцией в ML и BI |
