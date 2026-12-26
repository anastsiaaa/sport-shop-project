# Архитектурный эскиз

## Стиль
Многослойный монолит (Controller → Service → Repository). Обоснование: учебный проект 2–3 разработчиков, проще развёртывать, нет накладных расходов на межсервисное взаимодействие. При росте можно выделить Notification и Report в отдельные сервисы.

## Слои
- Presentation (Controller): REST API (FastAPI), валидация запросов, аутентификация.
- Business Logic (Service): ProjectService, StockService, NotificationService — бизнес-правила, транзакции.
- Data Access (Repository): ProductRepository, OrderRepository — доступ к БД через SQLAlchemy.
- Integration: Email-провайдер (SMTP), возможная интеграция с 1С (выгрузка CSV).

## Стек
- Язык: Python 3.12
- Фреймворк: FastAPI
- БД: PostgreSQL 16
- ORM: SQLAlchemy 2.x
- Тесты: pytest + httpx
- CI/CD: GitHub Actions
- Документация: Markdown + Mermaid

## Диаграмма компонентов

```mermaid
flowchart TB
    UI[Web UI / Клиент] --> API[REST API FastAPI]
    API --> CTRL[Controllers]
    CTRL --> SVC[Service Layer]
    SVC --> REPO[Repository Layer]
    REPO --> DB[(PostgreSQL)]
    SVC --> NS[NotificationService]
    NS --> SMTP[Email Provider]
    SVC --> RPT[ReportService]
    RPT --> DB
    subgraph Monolith
        CTRL
        SVC
        REPO
    end
```