# 04. Docker Compose для локальной разработки

## Содержание
- [Что такое Docker Compose?](#что-такое-docker-compose)
- [Основной docker-compose.yml](#основной-docker-composeyml)
- [Docker Compose для разработки](#docker-compose-для-разработки)
- [Объяснение конфигурации](#объяснение-конфигурации)
- [Работа с Docker Compose](#работа-с-docker-compose)
- [Сети и взаимодействие сервисов](#сети-и-взаимодействие-сервисов)
- [Volumes и персистентность данных](#volumes-и-персистентность-данных)
- [Отладка и troubleshooting](#отладка-и-troubleshooting)

---

## Что такое Docker Compose?

**Docker Compose** — это инструмент для определения и запуска многоконтейнерных Docker-приложений. Вместо того чтобы запускать каждый контейнер отдельными командами `docker run`, вы описываете всю инфраструктуру в одном YAML-файле.

### Преимущества Docker Compose

| Преимущество | Описание |
|--------------|----------|
| Декларативность | Вся инфраструктура описана в файле |
| Простота запуска | Одна команда запускает всё |
| Изоляция | Каждый проект в своей сети |
| Воспроизводимость | Одинаковое окружение у всех разработчиков |
| Легко масштабировать | `docker-compose up --scale worker=3` |

### Docker Compose vs Kubernetes

| Docker Compose | Kubernetes |
|----------------|------------|
| Для локальной разработки | Для production |
| Один хост (машина) | Кластер из множества машин |
| Простая конфигурация | Мощный, но сложный |
| Нет автовосстановления | Автоматическое восстановление |

---

## Основной docker-compose.yml

Создайте файл `docker-compose.yml` в корне проекта:

```yaml
# docker-compose.yml

version: "3.9"

services:
  # ===========================================
  # Frontend - React SPA
  # ===========================================
  frontend:
    build:
      context: ./services/frontend
      dockerfile: Dockerfile
    ports:
      - "3000:80"
    depends_on:
      - bff
    environment:
      - VITE_API_URL=http://localhost:8000
    networks:
      - ml-network
    restart: unless-stopped

  # ===========================================
  # BFF - Backend For Frontend
  # ===========================================
  bff:
    build:
      context: ./services/bff
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    depends_on:
      postgres:
        condition: service_healthy
      kafka:
        condition: service_healthy
    environment:
      - DATABASE_URL=postgresql://mluser:mlpassword@postgres:5432/mlplatform
      - KAFKA_BOOTSTRAP_SERVERS=kafka:29092
      - ARTIFACT_SERVICE_URL=http://artifact-service:8001
      - JWT_SECRET_KEY=dev-secret-key-change-in-production
      - ENVIRONMENT=development
      - DEBUG=true
    networks:
      - ml-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

  # ===========================================
  # Train Worker - ML Training
  # ===========================================
  train-worker:
    build:
      context: ./services/train-worker
      dockerfile: Dockerfile
    depends_on:
      kafka:
        condition: service_healthy
    environment:
      - KAFKA_BOOTSTRAP_SERVERS=kafka:29092
      - KAFKA_GROUP_ID=train-workers
      - AWS_ACCESS_KEY_ID=${AWS_ACCESS_KEY_ID}
      - AWS_SECRET_ACCESS_KEY=${AWS_SECRET_ACCESS_KEY}
      - AWS_S3_BUCKET=${AWS_S3_BUCKET}
      - AWS_REGION=${AWS_REGION:-us-east-1}
      - DATABASE_URL=postgresql://mluser:mlpassword@postgres:5432/mlplatform
    networks:
      - ml-network
    restart: unless-stopped
    # Можно масштабировать: docker-compose up --scale train-worker=3
    deploy:
      replicas: 2

  # ===========================================
  # Artifact Service - S3 Management
  # ===========================================
  artifact-service:
    build:
      context: ./services/artifact-service
      dockerfile: Dockerfile
    ports:
      - "8001:8001"
    environment:
      - AWS_ACCESS_KEY_ID=${AWS_ACCESS_KEY_ID}
      - AWS_SECRET_ACCESS_KEY=${AWS_SECRET_ACCESS_KEY}
      - AWS_S3_BUCKET=${AWS_S3_BUCKET}
      - AWS_REGION=${AWS_REGION:-us-east-1}
    networks:
      - ml-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8001/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  # ===========================================
  # PostgreSQL - Database
  # ===========================================
  postgres:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=mluser
      - POSTGRES_PASSWORD=mlpassword
      - POSTGRES_DB=mlplatform
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./scripts/init-db.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - ml-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U mluser -d mlplatform"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ===========================================
  # Zookeeper - Required for Kafka
  # ===========================================
  zookeeper:
    image: confluentinc/cp-zookeeper:7.5.0
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    volumes:
      - zookeeper_data:/var/lib/zookeeper/data
      - zookeeper_log:/var/lib/zookeeper/log
    networks:
      - ml-network
    restart: unless-stopped

  # ===========================================
  # Kafka - Message Broker
  # ===========================================
  kafka:
    image: confluentinc/cp-kafka:7.5.0
    ports:
      - "9092:9092"
    depends_on:
      - zookeeper
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:29092,PLAINTEXT_HOST://localhost:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: "true"
    volumes:
      - kafka_data:/var/lib/kafka/data
    networks:
      - ml-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "kafka-broker-api-versions", "--bootstrap-server", "localhost:9092"]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 30s

  # ===========================================
  # Kafka UI - Web interface for Kafka
  # ===========================================
  kafka-ui:
    image: provectuslabs/kafka-ui:latest
    ports:
      - "8080:8080"
    depends_on:
      - kafka
    environment:
      - KAFKA_CLUSTERS_0_NAME=local
      - KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=kafka:29092
      - KAFKA_CLUSTERS_0_ZOOKEEPER=zookeeper:2181
    networks:
      - ml-network

# ===========================================
# Networks
# ===========================================
networks:
  ml-network:
    driver: bridge

# ===========================================
# Volumes
# ===========================================
volumes:
  postgres_data:
  kafka_data:
  zookeeper_data:
  zookeeper_log:
```

---

## Docker Compose для разработки

Для разработки удобно использовать **override файл** с hot-reload:

```yaml
# docker-compose.dev.yml

version: "3.9"

services:
  # Frontend с hot-reload
  frontend:
    build:
      context: ./services/frontend
      dockerfile: Dockerfile.dev
    ports:
      - "3000:3000"
    volumes:
      - ./services/frontend/src:/app/src:ro
      - ./services/frontend/public:/app/public:ro
    environment:
      - VITE_API_URL=http://localhost:8000
    command: npm run dev -- --host 0.0.0.0

  # BFF с hot-reload
  bff:
    build:
      context: ./services/bff
      dockerfile: Dockerfile
    volumes:
      - ./services/bff/app:/app/app:ro
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

  # Train Worker с hot-reload
  train-worker:
    volumes:
      - ./services/train-worker/app:/app/app:ro
    # Worker перезапускается при изменении кода

  # Artifact Service с hot-reload
  artifact-service:
    volumes:
      - ./services/artifact-service/app:/app/app:ro
    command: uvicorn app.main:app --host 0.0.0.0 --port 8001 --reload

  # pgAdmin для управления PostgreSQL
  pgadmin:
    image: dpage/pgadmin4:latest
    ports:
      - "5050:80"
    environment:
      - PGADMIN_DEFAULT_EMAIL=admin@admin.com
      - PGADMIN_DEFAULT_PASSWORD=admin
    volumes:
      - pgadmin_data:/var/lib/pgadmin
    networks:
      - ml-network

volumes:
  pgadmin_data:
```

### Dockerfile.dev для Frontend

```dockerfile
# services/frontend/Dockerfile.dev

FROM node:20-alpine

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

# Код монтируется как volume, не копируем
# COPY . .

EXPOSE 3000

CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
```

### Запуск с override файлом

```bash
# Основной compose + dev override
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up

# Или через переменную окружения
export COMPOSE_FILE=docker-compose.yml:docker-compose.dev.yml
docker-compose up
```

---

## Объяснение конфигурации

### Структура сервиса

```yaml
services:
  bff:                              # Имя сервиса (используется как hostname)
    build:                          # Настройки сборки образа
      context: ./services/bff       # Путь к директории с Dockerfile
      dockerfile: Dockerfile        # Имя Dockerfile (по умолчанию Dockerfile)
    image: ml-platform-bff:latest   # Имя образа (опционально)
    ports:                          # Проброс портов
      - "8000:8000"                 # host:container
    depends_on:                     # Зависимости от других сервисов
      postgres:
        condition: service_healthy  # Ждать пока postgres будет healthy
    environment:                    # Переменные окружения
      - DATABASE_URL=postgresql://...
    env_file:                       # Файл с переменными
      - .env
    volumes:                        # Монтирование директорий
      - ./services/bff/app:/app/app:ro
    networks:                       # Сети
      - ml-network
    restart: unless-stopped         # Политика перезапуска
    healthcheck:                    # Проверка здоровья
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s
```

### depends_on с условиями

```yaml
depends_on:
  postgres:
    condition: service_healthy    # Ждать healthcheck
  kafka:
    condition: service_started    # Ждать только запуска (не проверяет готовность)
```

**Важно:** `depends_on` контролирует только порядок запуска, но не гарантирует готовность сервиса. Используйте `condition: service_healthy` с healthcheck.

### healthcheck

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
  interval: 30s      # Как часто проверять
  timeout: 10s       # Таймаут проверки
  retries: 3         # Сколько неудачных попыток до unhealthy
  start_period: 10s  # Время на старт (неудачи не считаются)
```

### Политики restart

| Политика | Описание |
|----------|----------|
| `no` | Не перезапускать |
| `always` | Всегда перезапускать |
| `on-failure` | Перезапускать только при ошибке |
| `unless-stopped` | Перезапускать, кроме явной остановки |

---

## Работа с Docker Compose

### Основные команды

```bash
# Запуск всех сервисов
docker-compose up

# Запуск в фоне (detached)
docker-compose up -d

# Запуск конкретных сервисов
docker-compose up -d postgres kafka bff

# Пересборка образов
docker-compose up --build

# Остановка
docker-compose stop

# Остановка и удаление контейнеров
docker-compose down

# Удаление вместе с volumes
docker-compose down -v

# Просмотр логов
docker-compose logs
docker-compose logs -f bff          # Follow логи конкретного сервиса
docker-compose logs --tail=100 bff  # Последние 100 строк

# Статус сервисов
docker-compose ps

# Выполнение команды в контейнере
docker-compose exec bff bash
docker-compose exec postgres psql -U mluser -d mlplatform

# Масштабирование
docker-compose up -d --scale train-worker=5

# Просмотр конфигурации (с подставленными переменными)
docker-compose config
```

### Полезные комбинации

```bash
# Полная пересборка с нуля
docker-compose down -v && docker-compose build --no-cache && docker-compose up -d

# Перезапуск одного сервиса
docker-compose restart bff

# Пересборка и перезапуск одного сервиса
docker-compose up -d --build bff

# Просмотр использования ресурсов
docker-compose top
docker stats
```

---

## Сети и взаимодействие сервисов

### Как сервисы общаются?

Docker Compose создаёт **виртуальную сеть**. Внутри этой сети сервисы обращаются друг к другу по **имени сервиса** как по hostname.

```yaml
networks:
  ml-network:
    driver: bridge
```

### Пример взаимодействия

```
┌─────────────────────────────────────────────────────────────────┐
│                        ml-network                                │
│                                                                  │
│  ┌──────────┐       ┌───────┐       ┌──────────┐                │
│  │ frontend │──────▶│  bff  │──────▶│ postgres │                │
│  │          │       │       │       │          │                │
│  │ :3000    │       │ :8000 │       │ :5432    │                │
│  └──────────┘       └───┬───┘       └──────────┘                │
│                         │                                        │
│                         │           ┌──────────────────┐        │
│                         └──────────▶│ artifact-service │        │
│                         │           │     :8001        │        │
│                         │           └──────────────────┘        │
│                         │                                        │
│                         ▼                                        │
│                    ┌─────────┐                                   │
│                    │  kafka  │                                   │
│                    │  :29092 │                                   │
│                    └────┬────┘                                   │
│                         │                                        │
│            ┌────────────┼────────────┐                          │
│            ▼            ▼            ▼                          │
│      ┌─────────┐  ┌─────────┐  ┌─────────┐                     │
│      │worker-1 │  │worker-2 │  │worker-3 │                     │
│      └─────────┘  └─────────┘  └─────────┘                     │
└─────────────────────────────────────────────────────────────────┘
```

### URL для подключения внутри сети

```python
# В коде BFF
DATABASE_URL = "postgresql://mluser:mlpassword@postgres:5432/mlplatform"
#                                              ^^^^^^^^ hostname = имя сервиса

KAFKA_BOOTSTRAP_SERVERS = "kafka:29092"
#                          ^^^^^ hostname = имя сервиса

ARTIFACT_SERVICE_URL = "http://artifact-service:8001"
```

### Порты: внутренние vs внешние

```yaml
kafka:
  ports:
    - "9092:9092"  # Доступ с хоста (localhost:9092)
  environment:
    KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:29092,PLAINTEXT_HOST://localhost:9092
    #                                      ^^^^^^^^^^^^ для контейнеров (порт 29092)
    #                                                               ^^^^^^^^^^^^^^ для хоста
```

- **Внутри Docker сети:** `kafka:29092`
- **С хост-машины:** `localhost:9092`

---

## Volumes и персистентность данных

### Типы volumes

```yaml
volumes:
  # Named volume - управляется Docker
  postgres_data:

services:
  postgres:
    volumes:
      # Named volume
      - postgres_data:/var/lib/postgresql/data
      
      # Bind mount (директория хоста)
      - ./scripts/init-db.sql:/docker-entrypoint-initdb.d/init.sql:ro
      
      # Anonymous volume (не рекомендуется)
      - /var/lib/postgresql/data
```

### Named volumes vs Bind mounts

| Named Volume | Bind Mount |
|--------------|------------|
| `postgres_data:/data` | `./local:/data` |
| Управляется Docker | Управляется вами |
| Хранится в `/var/lib/docker/volumes` | Указанная директория |
| Подходит для production данных | Подходит для разработки (hot-reload) |
| Портативный | Зависит от структуры хоста |

### Флаги монтирования

```yaml
volumes:
  - ./src:/app/src:ro    # read-only (контейнер не может изменять)
  - ./data:/app/data:rw  # read-write (по умолчанию)
```

### Просмотр и управление volumes

```bash
# Список volumes
docker volume ls

# Информация о volume
docker volume inspect ml-experiments-platform_postgres_data

# Удаление неиспользуемых volumes
docker volume prune

# Удаление конкретного volume
docker volume rm ml-experiments-platform_postgres_data
```

---

## Переменные окружения

### Способы задания

```yaml
services:
  bff:
    # Способ 1: Inline
    environment:
      - DATABASE_URL=postgresql://...
      - DEBUG=true
    
    # Способ 2: Из .env файла
    env_file:
      - .env
      - .env.local  # переопределяет .env
    
    # Способ 3: Из переменных хоста
    environment:
      - AWS_ACCESS_KEY_ID  # без значения = берёт из хоста
```

### Файл .env

```bash
# .env
DATABASE_URL=postgresql://mluser:mlpassword@postgres:5432/mlplatform
AWS_ACCESS_KEY_ID=AKIAXXXXXXXXXXXXXXXX
AWS_SECRET_ACCESS_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
AWS_S3_BUCKET=ml-experiments-bucket
AWS_REGION=us-east-1
JWT_SECRET_KEY=super-secret-key
```

### Интерполяция переменных

```yaml
services:
  bff:
    environment:
      - DATABASE_URL=${DATABASE_URL:-postgresql://default@localhost/db}
      #                             ^^ значение по умолчанию
      - AWS_REGION=${AWS_REGION}    # обязательная переменная
```

---

## Отладка и troubleshooting

### Проверка конфигурации

```bash
# Валидация docker-compose.yml
docker-compose config

# Показать итоговую конфигурацию с подставленными переменными
docker-compose config --resolve-image-digests
```

### Частые проблемы

#### 1. Сервис не запускается

```bash
# Проверить логи
docker-compose logs bff

# Проверить статус
docker-compose ps

# Запустить интерактивно для отладки
docker-compose run --rm bff bash
```

#### 2. Сервис не может подключиться к другому

```bash
# Проверить что оба в одной сети
docker network inspect ml-experiments-platform_ml-network

# Проверить DNS разрешение из контейнера
docker-compose exec bff nslookup postgres
docker-compose exec bff ping postgres
```

#### 3. Порт уже занят

```bash
# Найти процесс на порту
lsof -i :8000
# или
netstat -tlnp | grep 8000

# Остановить процесс или изменить порт в docker-compose
```

#### 4. Изменения в коде не применяются

```bash
# Пересобрать образ
docker-compose build --no-cache bff
docker-compose up -d bff

# Или удалить всё и начать заново
docker-compose down -v
docker-compose up --build
```

#### 5. Не хватает места на диске

```bash
# Очистка неиспользуемых ресурсов
docker system prune -a --volumes

# Проверить использование
docker system df
```

### Полезные команды для отладки

```bash
# Зайти в контейнер
docker-compose exec bff bash

# Проверить переменные окружения
docker-compose exec bff env

# Проверить сетевые подключения
docker-compose exec bff netstat -tlnp

# Проверить процессы
docker-compose exec bff ps aux

# Просмотр файлов
docker-compose exec bff ls -la /app
```

---

## Скрипт инициализации базы данных

Создайте `scripts/init-db.sql`:

```sql
-- scripts/init-db.sql

-- Создание расширений
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Таблица пользователей
CREATE TABLE IF NOT EXISTS users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Таблица датасетов
CREATE TABLE IF NOT EXISTS datasets (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    s3_path VARCHAR(500) NOT NULL,
    rows_count INTEGER,
    columns_count INTEGER,
    file_size_bytes BIGINT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Таблица экспериментов
CREATE TABLE IF NOT EXISTS experiments (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    dataset_id UUID REFERENCES datasets(id) ON DELETE CASCADE,
    name VARCHAR(255),
    model_type VARCHAR(100) NOT NULL,
    hyperparameters JSONB DEFAULT '{}',
    status VARCHAR(50) DEFAULT 'pending',
    metrics JSONB,
    error_message TEXT,
    started_at TIMESTAMP WITH TIME ZONE,
    finished_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Таблица артефактов
CREATE TABLE IF NOT EXISTS artifacts (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    experiment_id UUID REFERENCES experiments(id) ON DELETE CASCADE,
    type VARCHAR(50) NOT NULL,  -- 'model', 'report', 'log'
    s3_path VARCHAR(500) NOT NULL,
    file_size_bytes BIGINT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Индексы
CREATE INDEX IF NOT EXISTS idx_datasets_user_id ON datasets(user_id);
CREATE INDEX IF NOT EXISTS idx_experiments_user_id ON experiments(user_id);
CREATE INDEX IF NOT EXISTS idx_experiments_dataset_id ON experiments(dataset_id);
CREATE INDEX IF NOT EXISTS idx_experiments_status ON experiments(status);
CREATE INDEX IF NOT EXISTS idx_artifacts_experiment_id ON artifacts(experiment_id);

-- Тестовый пользователь (только для разработки!)
INSERT INTO users (email, password_hash) 
VALUES ('test@example.com', '$2b$12$LQv3c1yqBWVHxkd0LHAkCOYz6TtxMQJqhN8/X4.VTtYA/AlMy5S.m')
ON CONFLICT (email) DO NOTHING;
-- Пароль: password123
```

---

## Следующие шаги

Теперь вы можете запустить всю инфраструктуру локально:

```bash
# Скопируйте .env.example в .env и заполните значения
cp .env.example .env

# Запустите всё
docker-compose up -d

# Проверьте статус
docker-compose ps

# Откройте в браузере
# Frontend: http://localhost:3000
# BFF API: http://localhost:8000/docs
# Kafka UI: http://localhost:8080
# pgAdmin: http://localhost:5050
```

➡️ [05. Основы Kubernetes](./05-kubernetes-basics.md)

---

## Чеклист

- [ ] Создан docker-compose.yml с основными сервисами
- [ ] Создан docker-compose.dev.yml для разработки
- [ ] Настроены healthcheck для всех сервисов
- [ ] Созданы volumes для персистентности данных
- [ ] Настроена сеть для взаимодействия сервисов
- [ ] Создан .env файл с переменными окружения
- [ ] Создан скрипт инициализации базы данных
- [ ] Все сервисы успешно запускаются через `docker-compose up`

