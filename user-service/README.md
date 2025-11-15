# User Service

Сервис управления пользователями, балансами и группами репутации.

## Технологии

- Go 1.25.1
- gRPC/Protobuf
- PostgreSQL
- SQLX

## Порт

По умолчанию сервис запускается на порту **8081**.

## Запуск

### Docker

```bash
docker build -t user-service .
docker run -p 8081:8081 user-service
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
- `sql.username` - пользователь БД
- `sql.password` - пароль БД
- `sql.name` - имя БД

## API

Сервис предоставляет gRPC API для работы с:
- Пользователями
- Балансами
- Группами репутации

