# Customer Service

Сервис управления клиентами и обратной связью.

## Технологии

- Go 1.25.1
- gRPC/Protobuf
- PostgreSQL
- SQLX

## Порт

По умолчанию сервис запускается на порту **8082**.

## Запуск

### Docker

```bash
docker build -t customer-service .
docker run -p 8082:8082 customer-service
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

## API

Сервис предоставляет gRPC API для работы с клиентами и обратной связью.

