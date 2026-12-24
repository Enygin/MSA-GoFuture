# Исходные схемы текущего состояния GoFuture

В директории размещены схемы монолитной архитектуры GoFuture до начала декомпозиции. Для каждой схемы есть исходник `.puml` и отрендеренный `.png` для вставки в markdown-документы.

| Схема | Исходник | Рендер | Что показывает |
|---|---|---|---|
| C1 Context | [c1-context.puml](c1-context.puml) | [c1-context.png](c1-context.png) | Пользователи, система GoFuture, внешние системы |
| C2 Containers | [c2-containers.puml](c2-containers.puml) | [c2-containers.png](c2-containers.png) | Клиентские приложения, монолит, БД, очереди, мониторинг, CI/CD, аналитика |
| C3 Components | [c3-components.puml](c3-components.puml) | [c3-components.png](c3-components.png) | Доменные компоненты внутри монолита, Celery-задачи, связи |

## Вставка схем в markdown

Для вставки в markdown используйте `.png`:

```markdown
![C1 Context](current-state/c1-context.png)
![C2 Containers](current-state/c2-containers.png)
![C3 Components](current-state/c3-components.png)
```

## Ключевые характеристики текущего состояния

- **Монолит:** единая кодовая база на Django, все сервисы работают с одной PostgreSQL RDS.
- **Синхронные и асинхронные вызовы:** HTTP/REST + RabbitMQ (Celery).
- **Масштабирование:** вертикальное (EC2), ручное по алертам, без автоскейлинга.
- **Сборка:** > 30 минут из-за монолитной структуры.
- **Мониторинг:** Prometheus, Grafana, Loki, Alertmanager — без сложных настроек.
- **Аналитика:** Spark/Flink → ClickHouse → DataLens.
- **CI/CD:** Jenkins, Docker builds, Docker Registry, Docker-based deployment.
- **Внешние интеграции:** Яндекс Пэй, Яндекс Карты, FCM/APNS/Huawei Push, банковские API.
