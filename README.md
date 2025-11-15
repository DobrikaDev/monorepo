# Monorepo - Hackathon Max

Монорепозиторий для проекта Hackathon Max, содержащий все микросервисы.

## Структура

```
monorepo/
├── customer-service/    # Сервис управления клиентами (порт 8082)
├── Dobrika-Search/      # Поисковый движок на C++ (порт 8088)
├── max-bot/             # MAX бот (порт 8080)
├── task-service/        # Сервис управления задачами (порт 8083)
├── user-service/        # Сервис управления пользователями (порт 8081)
├── docker-compose.yml   # Docker Compose для всех сервисов
└── README.md            # Этот файл
```

## Сервисы

### 1. User Service (порт 8081)
Сервис управления пользователями, балансами и группами репутации.
- **Технологии**: Go, gRPC, PostgreSQL
- **README**: [user-service/README.md](./user-service/README.md)

### 2. Customer Service (порт 8082)
Сервис управления клиентами и обратной связью.
- **Технологии**: Go, gRPC, PostgreSQL
- **README**: [customer-service/README.md](./customer-service/README.md)

### 3. Task Service (порт 8083)
Сервис управления задачами с интеграцией поиска.
- **Технологии**: Go, gRPC, PostgreSQL
- **Зависимости**: Dobrika-Search
- **README**: [task-service/README.md](./task-service/README.md)

### 4. Dobrika-Search (порт 8088)
Поисковый движок на C++ с использованием Xapian.
- **Технологии**: C++17, Drogon, Xapian, gRPC
- **README**: [Dobrika-Search/README.md](./Dobrika-Search/README.md)

### 5. Max Bot (порт 8080)
MAX бот для взаимодействия с системой.
- **Технологии**: Go, MAX Bot API, gRPC
- **Зависимости**: user-service, customer-service, task-service
- **README**: [max-bot/README.md](./max-bot/README.md)

## Быстрый старт

### Запуск всех сервисов через Docker Compose

```bash
# Сборка и запуск всех сервисов
docker-compose up --build

# Запуск в фоновом режиме
docker-compose up -d --build

# Просмотр логов
docker-compose logs -f

# Остановка всех сервисов
docker-compose down

# Остановка с удалением volumes
docker-compose down -v
```

### Проверка статуса сервисов

```bash
docker-compose ps
```

### Просмотр логов конкретного сервиса

```bash
docker-compose logs -f <service-name>
# Например:
docker-compose logs -f user-service
docker-compose logs -f max-bot
```

## Порты сервисов

| Сервис | Порт | Описание |
|--------|------|----------|
| max-bot | 8080 | MAX бот |
| user-service | 8081 | Сервис пользователей |
| customer-service | 8082 | Сервис клиентов |
| task-service | 8083 | Сервис задач |
| dobrika-search | 8088 | Поисковый движок |
| postgres | 5432 | PostgreSQL - общая база данных для всех сервисов |

## Инфраструктура

### База данных

Монорепозиторий использует одну общую базу данных PostgreSQL для всех сервисов:
- `postgres` - общая база данных (порт 5432)
  - Используется сервисами: user-service, customer-service, task-service
  - Все сервисы работают с одной базой данных `postgres`

### Сеть

Все сервисы подключены к внутренней Docker сети `monorepo-network`, что позволяет им общаться друг с другом по именам сервисов.

## Разработка

### Запуск отдельного сервиса

Каждый сервис может быть запущен независимо:

```bash
# Перейти в директорию сервиса
cd customer-service

# Собрать Docker образ
docker build -t customer-service .

# Запустить контейнер
docker run -p 8082:8082 customer-service
```

Подробности для каждого сервиса смотрите в соответствующих README файлах.

### Локальная разработка

Для локальной разработки отдельных сервисов используйте команды из README каждого сервиса. Убедитесь, что зависимости (базы данных, другие сервисы) запущены.

## Зависимости между сервисами

```
max-bot
  ├── user-service
  ├── customer-service
  └── task-service
       └── dobrika-search
```

## Troubleshooting

### Проблемы с портами

Если порты заняты, измените порты в `docker-compose.yml` или остановите конфликтующие сервисы.

### Проблемы с базой данных

Убедитесь, что volume для базы данных создан:
```bash
docker volume ls
```

При необходимости очистите volume:
```bash
docker-compose down -v
```

### Пересборка сервиса

Чтобы пересобрать конкретный сервис:
```bash
docker-compose build <service-name>
docker-compose up -d <service-name>
```


