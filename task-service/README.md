# Task Service

Сервис управления задачами.

## Технологии

- Go 1.25.1
- gRPC/Protobuf
- PostgreSQL
- SQLX

## Порт

По умолчанию сервис запускается на порту **8083**.

## Запуск

### Docker

```bash
docker build -t task-service .
docker run -p 8083:8083 task-service
```

### Локально

```bash
go run main.go
```

## Конфигурация

Конфигурация задается через файл `deployments/config.yaml`:

- `port` - порт сервиса
- `sql.host` - хост PostgreSQL
- `sql.port` - порт PostgreSQL
- `sql.user` - пользователь БД
- `sql.password` - пароль БД
- `sql.name` - имя БД
- `search.base_url` - URL поискового сервиса (Dobrika-Search)
- `search.index_timeout` - таймаут индексации
- `search.search_timeout` - таймаут поиска
- `search.scheduler_interval` - интервал планировщика
- `search.scheduler_batch_size` - размер батча для индексации
- `search.scheduler_max_retries` - максимальное количество повторных попыток

## Зависимости

Сервис использует:
- PostgreSQL - для хранения задач
- Dobrika-Search - для поиска и индексации задач

## API

Сервис предоставляет gRPC API для работы с задачами и их индексацией.

