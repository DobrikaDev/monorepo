# Max Bot

MAX-бот для взаимодействия с системой.

## Технологии

- Go 1.25.1
- gRPC/Protobuf
- MAX Bot API

## Порт

По умолчанию сервис запускается на порту **8080**.

## Запуск

### Docker

```bash
docker build -t max-bot .
docker run -p 8080:8080 max-bot
```

### Локально

```bash
go run main.go
```

## Конфигурация

Конфигурация задается через файл `deployments/config.yaml`:

- `max_token` - токен MAX Bot API
- `user_service_url` - URL сервиса пользователей
- `customer_service_url` - URL сервиса клиентов
- `task_service_url` - URL сервиса задач

## Зависимости

Бот взаимодействует с другими сервисами:
- user-service (порт 8081)
- customer-service (порт 8082)
- task-service (порт 8083)

