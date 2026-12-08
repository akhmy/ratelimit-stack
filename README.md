# Rate Limit Stack

Распределённый HTTP rate limiter на Go с использованием Redis и Lua. Реализует два алгоритма ограничения частоты запросов: **Sliding Window Log** и **Sliding Window Counter**. Общее состояние в Redis позволяет применять одинаковые лимиты при работе нескольких реплик сервиса.

## Возможности

- **Sliding Window Log** — хранит временные метки принятых запросов в Redis Sorted Set и удаляет устаревшие записи.
- **Sliding Window Counter** — использует счётчики текущего и предыдущего окон с весовым коэффициентом.
- Атомарная проверка лимита и обновление состояния в Lua-скриптах Redis.
- HTTP middleware с ответом `429 Too Many Requests` при превышении лимита.
- Конфигурация через переменные окружения; Docker Compose и Kubernetes-манифесты.

## Архитектура

```mermaid
flowchart LR
    Client[HTTP Client] --> Middleware[Rate Limit Middleware]
    Middleware --> Lua[Lua Script]
    Lua --> Redis[(Redis)]
    Middleware --> Handler[HTTP Handler]
```

Middleware вызывает метод `Allow` выбранного алгоритма. Redis хранит счётчики и записи запросов, а Lua выполняет проверку и обновление атомарно. В приложении оба алгоритма доступны для сравнения через отдельные маршруты.

## HTTP API

| Метод | Маршрут | Алгоритм |
| --- | --- | --- |
| GET | `/sliding-log` | Sliding Window Log |
| GET | `/sliding-counter` | Sliding Window Counter |

Успешный запрос возвращает `200 OK`, превышение лимита — `429 Too Many Requests`.

**Примечание:** сейчас middleware использует фиксированный идентификатор клиента `42`; лимит не разделяется по IP или пользователям.

## Запуск

Необходимы Docker и Docker Compose.

```bash
git clone https://github.com/akhmy/ratelimit-stack.git
cd ratelimit-stack
docker compose up -d --build
```

Проверка:

```bash
curl -i http://localhost:8080/sliding-log
curl -i http://localhost:8080/sliding-counter
```

При запуске через Compose по умолчанию разрешены **3 запроса за 60 секунд** для каждого алгоритма. Redis Insight доступен на http://localhost:5540.

### Конфигурация

| Переменная | Значение по умолчанию |
| --- | --- |
| `SERVER_ADDR` | `:8080` |
| `REDIS_ADDR` | обязательная |
| `RATE_LIMIT_KEY` | `rl` |
| `RATE_LIMIT_WINDOW` | `10s` |
| `RATE_LIMIT_LIMIT` | `3` |

Docker Compose задаёт `RATE_LIMIT_WINDOW=60s`.

## Kubernetes

В `ratelimit/k8s` находятся манифесты Redis, Redis Insight и HTTP-сервиса с двумя репликами. Обе реплики обращаются к общему Redis.

## Ограничения

- Идентификатор клиента захардкожен.
- При ошибке Redis middleware вызывает `panic`, а не возвращает контролируемый HTTP-ответ.
- Автоматизированные тесты пока отсутствуют.

**Стек:** Go, Redis, Lua, go-redis, Docker, Docker Compose, Kubernetes.
