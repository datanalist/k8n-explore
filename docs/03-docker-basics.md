# 03. Docker и контейнеризация

## Содержание
- [Что такое Docker?](#что-такое-docker)
- [Основные концепции](#основные-концепции)
- [Dockerfile: синтаксис и инструкции](#dockerfile-синтаксис-и-инструкции)
- [Dockerfile для Frontend](#dockerfile-для-frontend)
- [Dockerfile для BFF](#dockerfile-для-bff)
- [Dockerfile для Train Worker](#dockerfile-для-train-worker)
- [Dockerfile для Artifact Service](#dockerfile-для-artifact-service)
- [Оптимизация Docker-образов](#оптимизация-docker-образов)
- [Работа с Docker](#работа-с-docker)
- [Docker Registry](#docker-registry)

---

## Что такое Docker?

**Docker** — это платформа для разработки, доставки и запуска приложений в контейнерах.

### Проблема, которую решает Docker

Раньше разработчики сталкивались с проблемой "работает на моей машине":
- У одного разработчика Python 3.9, у другого 3.11
- На сервере другие версии библиотек
- Разные операционные системы ведут себя по-разному

**Docker решает эту проблему** — приложение упаковывается вместе со всеми зависимостями в **контейнер**, который работает одинаково везде.

### Аналогия

Представьте **контейнер** как грузовой контейнер на корабле:
- Внутри может быть что угодно (ваше приложение)
- Снаружи все контейнеры выглядят одинаково
- Их можно перевозить на любом корабле (сервере)
- Содержимое изолировано от внешнего мира

```
┌─────────────────────────────────────────────────────────────┐
│                        Host OS (Linux)                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │ Container 1 │  │ Container 2 │  │ Container 3 │          │
│  │ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │          │
│  │ │   App   │ │  │ │   App   │ │  │ │   App   │ │          │
│  │ ├─────────┤ │  │ ├─────────┤ │  │ ├─────────┤ │          │
│  │ │Python3.11│ │  │ │ Node 20 │ │  │ │  Java 17│ │          │
│  │ ├─────────┤ │  │ ├─────────┤ │  │ ├─────────┤ │          │
│  │ │  Libs   │ │  │ │  Libs   │ │  │ │  Libs   │ │          │
│  │ └─────────┘ │  │ └─────────┘ │  │ └─────────┘ │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
│                        Docker Engine                         │
└─────────────────────────────────────────────────────────────┘
```

---

## Основные концепции

### Image (Образ)

**Образ** — это неизменяемый шаблон для создания контейнеров. Содержит:
- Операционную систему (обычно минимальную, типа Alpine Linux)
- Runtime (Python, Node.js, Java)
- Зависимости (библиотеки)
- Ваше приложение
- Конфигурацию

Образ состоит из **слоёв** (layers). Каждая инструкция в Dockerfile создаёт новый слой.

```
┌─────────────────────────┐
│     Ваше приложение     │  <- COPY . /app
├─────────────────────────┤
│      Зависимости        │  <- RUN pip install
├─────────────────────────┤
│    Python 3.11-slim     │  <- FROM python:3.11-slim
├─────────────────────────┤
│     Debian Linux        │  <- базовый образ
└─────────────────────────┘
```

### Container (Контейнер)

**Контейнер** — это запущенный экземпляр образа. Отношение как класс и объект в программировании:
- Image = Класс
- Container = Объект (instance)

Из одного образа можно создать много контейнеров.

### Dockerfile

**Dockerfile** — это текстовый файл с инструкциями для сборки образа.

### Registry

**Registry** — это хранилище образов. Примеры:
- **Docker Hub** — публичный registry (hub.docker.com)
- **GitHub Container Registry** (ghcr.io) — связан с GitHub
- **Amazon ECR** — registry в AWS
- **Private Registry** — свой собственный

---

## Dockerfile: синтаксис и инструкции

### Основные инструкции

| Инструкция | Описание | Пример |
|------------|----------|--------|
| `FROM` | Базовый образ | `FROM python:3.11-slim` |
| `WORKDIR` | Рабочая директория | `WORKDIR /app` |
| `COPY` | Копирование файлов | `COPY . /app` |
| `ADD` | Копирование + распаковка архивов | `ADD app.tar.gz /app` |
| `RUN` | Выполнение команды при сборке | `RUN pip install -r requirements.txt` |
| `ENV` | Переменная окружения | `ENV PYTHONUNBUFFERED=1` |
| `EXPOSE` | Документирование порта | `EXPOSE 8000` |
| `CMD` | Команда запуска по умолчанию | `CMD ["python", "main.py"]` |
| `ENTRYPOINT` | Точка входа (не переопределяется) | `ENTRYPOINT ["python"]` |
| `ARG` | Аргумент сборки | `ARG VERSION=1.0` |
| `USER` | Пользователь для запуска | `USER appuser` |
| `HEALTHCHECK` | Проверка здоровья | `HEALTHCHECK CMD curl -f http://localhost/health` |

### Разница между CMD и ENTRYPOINT

```dockerfile
# CMD — можно переопределить при запуске
CMD ["python", "app.py"]
# docker run myimage python other.py  <- запустит other.py

# ENTRYPOINT — фиксированная команда
ENTRYPOINT ["python"]
CMD ["app.py"]
# docker run myimage other.py  <- запустит python other.py
```

### Разница между COPY и ADD

```dockerfile
# COPY — простое копирование (предпочтительно)
COPY requirements.txt .
COPY src/ /app/src/

# ADD — дополнительные возможности (избегайте если не нужны)
ADD https://example.com/file.tar.gz /app/  # скачает и распакует
ADD archive.tar.gz /app/                    # распакует архив
```

**Правило:** Используйте `COPY`, если не нужны специальные возможности `ADD`.

---

## Dockerfile для Frontend

### Многоэтапная сборка (Multi-stage build)

Для Frontend используем **многоэтапную сборку**:
1. **Этап 1 (builder):** Устанавливаем Node.js, собираем приложение
2. **Этап 2 (production):** Копируем только собранные файлы в nginx

Это уменьшает размер итогового образа с ~1GB до ~50MB.

### Dockerfile

```dockerfile
# services/frontend/Dockerfile

# ============================================
# Этап 1: Сборка приложения
# ============================================
FROM node:20-alpine AS builder

# Устанавливаем рабочую директорию
WORKDIR /app

# Копируем файлы зависимостей отдельно для кэширования
COPY package.json package-lock.json ./

# Устанавливаем зависимости
# --frozen-lockfile гарантирует точное соответствие lock-файлу
RUN npm ci --frozen-lockfile

# Копируем исходный код
COPY . .

# Собираем production-версию
RUN npm run build

# ============================================
# Этап 2: Production образ
# ============================================
FROM nginx:alpine AS production

# Копируем собранное приложение из builder
COPY --from=builder /app/dist /usr/share/nginx/html

# Копируем конфигурацию nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Nginx работает на порту 80
EXPOSE 80

# Запускаем nginx в foreground режиме
CMD ["nginx", "-g", "daemon off;"]
```

### Конфигурация nginx

```nginx
# services/frontend/nginx.conf

server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    # Gzip сжатие
    gzip on;
    gzip_types text/plain text/css application/json application/javascript;

    # SPA: все запросы направляем на index.html
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Проксирование API запросов на BFF
    location /api {
        proxy_pass http://bff:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # Health check для Kubernetes
    location /health {
        return 200 'OK';
        add_header Content-Type text/plain;
    }

    # Кэширование статики
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

### Объяснение каждой строки

```dockerfile
FROM node:20-alpine AS builder
```
- `FROM` — начинаем с базового образа
- `node:20-alpine` — Node.js версии 20 на Alpine Linux (минимальный размер)
- `AS builder` — даём имя этому этапу для ссылки позже

```dockerfile
COPY package.json package-lock.json ./
RUN npm ci --frozen-lockfile
```
- Сначала копируем **только** файлы зависимостей
- Устанавливаем зависимости
- **Зачем отдельно?** Docker кэширует слои. Если код изменился, но зависимости нет — не нужно заново устанавливать npm пакеты

```dockerfile
COPY --from=builder /app/dist /usr/share/nginx/html
```
- `--from=builder` — берём файлы из этапа `builder`
- Копируем только папку `dist` (собранное приложение)
- Node.js и node_modules остаются в builder и не попадают в итоговый образ

---

## Dockerfile для BFF

```dockerfile
# services/bff/Dockerfile

# ============================================
# Этап 1: Базовый образ с зависимостями
# ============================================
FROM python:3.11-slim AS base

# Отключаем создание .pyc файлов и буферизацию вывода
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    # Poetry configuration
    POETRY_VERSION=1.7.1 \
    POETRY_HOME="/opt/poetry" \
    POETRY_VIRTUALENVS_CREATE=false

# Добавляем poetry в PATH
ENV PATH="$POETRY_HOME/bin:$PATH"

# Устанавливаем системные зависимости
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Устанавливаем Poetry
RUN curl -sSL https://install.python-poetry.org | python3 -

WORKDIR /app

# ============================================
# Этап 2: Установка зависимостей
# ============================================
FROM base AS dependencies

# Копируем файлы зависимостей
COPY pyproject.toml poetry.lock ./

# Устанавливаем только production зависимости
RUN poetry install --no-interaction --no-ansi --no-root --only main

# ============================================
# Этап 3: Production образ
# ============================================
FROM base AS production

# Создаём непривилегированного пользователя
RUN groupadd --gid 1000 appgroup && \
    useradd --uid 1000 --gid appgroup --shell /bin/bash appuser

WORKDIR /app

# Копируем установленные зависимости
COPY --from=dependencies /usr/local/lib/python3.11/site-packages /usr/local/lib/python3.11/site-packages
COPY --from=dependencies /usr/local/bin /usr/local/bin

# Копируем код приложения
COPY --chown=appuser:appgroup app/ ./app/
COPY --chown=appuser:appgroup alembic/ ./alembic/
COPY --chown=appuser:appgroup alembic.ini ./

# Переключаемся на непривилегированного пользователя
USER appuser

# Документируем порт
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# Запускаем приложение
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Альтернативный вариант с requirements.txt

Если вы не используете Poetry:

```dockerfile
# services/bff/Dockerfile (с requirements.txt)

FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Системные зависимости
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Создаём пользователя
RUN groupadd --gid 1000 appgroup && \
    useradd --uid 1000 --gid appgroup --shell /bin/bash appuser

# Устанавливаем Python зависимости
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Копируем код
COPY --chown=appuser:appgroup . .

USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## Dockerfile для Train Worker

```dockerfile
# services/train-worker/Dockerfile

FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Системные зависимости для scikit-learn и генерации PDF
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libgomp1 \
    curl \
    # Для генерации PDF (WeasyPrint или ReportLab)
    libpango-1.0-0 \
    libpangocairo-1.0-0 \
    libgdk-pixbuf2.0-0 \
    libffi-dev \
    shared-mime-info \
    && rm -rf /var/lib/apt/lists/*

# Создаём пользователя
RUN groupadd --gid 1000 appgroup && \
    useradd --uid 1000 --gid appgroup --shell /bin/bash appuser

# Устанавливаем зависимости
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Копируем код
COPY --chown=appuser:appgroup app/ ./app/

USER appuser

# Worker не слушает порт, но добавим healthcheck через файл
HEALTHCHECK --interval=30s --timeout=10s --start-period=10s --retries=3 \
    CMD test -f /tmp/worker_healthy || exit 1

# Запускаем воркер
CMD ["python", "-m", "app.main"]
```

### requirements.txt для Train Worker

```txt
# services/train-worker/requirements.txt

# ML
scikit-learn>=1.3.0
pandas>=2.0.0
numpy>=1.24.0

# Kafka
confluent-kafka>=2.2.0

# S3
boto3>=1.28.0

# PDF генерация
reportlab>=4.0.0
# или weasyprint>=59.0

# Утилиты
pydantic>=2.0.0
pydantic-settings>=2.0.0
python-dotenv>=1.0.0
structlog>=23.1.0
```

---

## Dockerfile для Artifact Service

```dockerfile
# services/artifact-service/Dockerfile

FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*

RUN groupadd --gid 1000 appgroup && \
    useradd --uid 1000 --gid appgroup --shell /bin/bash appuser

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY --chown=appuser:appgroup app/ ./app/

USER appuser

EXPOSE 8001

HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8001/health || exit 1

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8001"]
```

### requirements.txt для Artifact Service

```txt
# services/artifact-service/requirements.txt

fastapi>=0.100.0
uvicorn[standard]>=0.23.0
boto3>=1.28.0
python-multipart>=0.0.6
pydantic>=2.0.0
pydantic-settings>=2.0.0
structlog>=23.1.0
```

---

## Оптимизация Docker-образов

### 1. Используйте минимальные базовые образы

| Образ | Размер | Когда использовать |
|-------|--------|-------------------|
| `python:3.11` | ~1GB | Не рекомендуется для production |
| `python:3.11-slim` | ~150MB | Хороший баланс размера и функциональности |
| `python:3.11-alpine` | ~50MB | Минимальный, но могут быть проблемы с некоторыми пакетами |

### 2. Многоэтапная сборка

```dockerfile
# Плохо: всё в одном образе
FROM python:3.11
COPY . .
RUN pip install -r requirements.txt
CMD ["python", "app.py"]
# Размер: ~1GB (включает компиляторы, dev зависимости)

# Хорошо: многоэтапная сборка
FROM python:3.11-slim AS builder
COPY requirements.txt .
RUN pip install --user -r requirements.txt

FROM python:3.11-slim
COPY --from=builder /root/.local /root/.local
COPY app/ ./app/
CMD ["python", "-m", "app.main"]
# Размер: ~200MB
```

### 3. Оптимизируйте слои для кэширования

```dockerfile
# Плохо: при любом изменении кода пересобираются зависимости
COPY . .
RUN pip install -r requirements.txt

# Хорошо: зависимости кэшируются отдельно
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

### 4. Используйте .dockerignore

Создайте файл `.dockerignore` чтобы не копировать ненужные файлы:

```dockerignore
# .dockerignore

# Git
.git
.gitignore

# Python
__pycache__
*.py[cod]
.venv
venv
.env
*.egg-info

# IDE
.idea
.vscode
*.swp

# Tests
tests/
pytest.ini
.coverage

# Documentation
docs/
*.md
!README.md

# Docker
Dockerfile*
docker-compose*
.docker

# Node (для frontend)
node_modules

# Misc
.DS_Store
*.log
```

### 5. Удаляйте кэш менеджеров пакетов

```dockerfile
# Python
RUN pip install --no-cache-dir -r requirements.txt

# APT
RUN apt-get update && apt-get install -y \
    package1 \
    package2 \
    && rm -rf /var/lib/apt/lists/*

# npm
RUN npm ci --frozen-lockfile && npm cache clean --force
```

---

## Работа с Docker

### Основные команды

```bash
# Сборка образа
docker build -t ml-platform-bff:latest ./services/bff

# Сборка с указанием Dockerfile
docker build -f Dockerfile.dev -t ml-platform-bff:dev ./services/bff

# Просмотр образов
docker images

# Запуск контейнера
docker run -d -p 8000:8000 --name bff ml-platform-bff:latest

# Просмотр запущенных контейнеров
docker ps

# Просмотр всех контейнеров (включая остановленные)
docker ps -a

# Логи контейнера
docker logs bff
docker logs -f bff  # следить за логами

# Выполнение команды в контейнере
docker exec -it bff bash
docker exec bff python -c "print('hello')"

# Остановка контейнера
docker stop bff

# Удаление контейнера
docker rm bff

# Удаление образа
docker rmi ml-platform-bff:latest

# Очистка неиспользуемых ресурсов
docker system prune -a
```

### Полезные флаги docker run

```bash
docker run \
    -d \                              # Detached mode (в фоне)
    -p 8000:8000 \                    # Проброс портов host:container
    -v $(pwd)/data:/app/data \        # Монтирование директории
    -e DATABASE_URL=postgres://... \  # Переменная окружения
    --env-file .env \                 # Файл с переменными
    --name bff \                      # Имя контейнера
    --network ml-network \            # Сеть Docker
    --restart unless-stopped \        # Политика перезапуска
    --memory 512m \                   # Лимит памяти
    --cpus 0.5 \                      # Лимит CPU
    ml-platform-bff:latest
```

---

## Docker Registry

### GitHub Container Registry (ghcr.io)

Мы будем использовать **GitHub Container Registry** — он интегрирован с GitHub и бесплатен для публичных репозиториев.

### Авторизация

```bash
# Создайте Personal Access Token в GitHub Settings → Developer settings
# С правами: read:packages, write:packages, delete:packages

# Логин в registry
echo $GITHUB_TOKEN | docker login ghcr.io -u USERNAME --password-stdin
```

### Именование образов

```
ghcr.io/{owner}/{image-name}:{tag}

Примеры:
ghcr.io/myusername/ml-platform-frontend:1.0.0
ghcr.io/myusername/ml-platform-frontend:latest
ghcr.io/myusername/ml-platform-bff:v1.2.3
ghcr.io/myusername/ml-platform-bff:main-abc1234
```

### Публикация образа

```bash
# Сборка с тегом для registry
docker build -t ghcr.io/myusername/ml-platform-bff:1.0.0 ./services/bff

# Публикация
docker push ghcr.io/myusername/ml-platform-bff:1.0.0

# Множественные теги
docker tag ghcr.io/myusername/ml-platform-bff:1.0.0 ghcr.io/myusername/ml-platform-bff:latest
docker push ghcr.io/myusername/ml-platform-bff:latest
```

### Скачивание образа

```bash
docker pull ghcr.io/myusername/ml-platform-bff:1.0.0
```

---

## Структура итоговых Dockerfile

```
services/
├── frontend/
│   ├── Dockerfile          # Multi-stage: node → nginx
│   ├── Dockerfile.dev      # Для локальной разработки с hot-reload
│   └── nginx.conf
├── bff/
│   ├── Dockerfile          # Python slim с Poetry
│   └── requirements.txt    # или pyproject.toml
├── train-worker/
│   ├── Dockerfile          # Python slim с ML библиотеками
│   └── requirements.txt
└── artifact-service/
    ├── Dockerfile          # Python slim
    └── requirements.txt
```

---

## Проверка образов

### Анализ размера слоёв

```bash
# Просмотр истории образа
docker history ml-platform-bff:latest

# Детальная информация
docker inspect ml-platform-bff:latest
```

### Сканирование уязвимостей

```bash
# Docker Scout (встроен в Docker Desktop)
docker scout cves ml-platform-bff:latest

# Trivy (отдельный инструмент)
trivy image ml-platform-bff:latest
```

---

## Следующие шаги

Теперь у вас есть Dockerfile для каждого сервиса. Переходите к:

➡️ [04. Docker Compose для локальной разработки](./04-docker-compose-local.md)

---

## Чеклист

- [ ] Создан Dockerfile для Frontend (multi-stage с nginx)
- [ ] Создан Dockerfile для BFF (Python + FastAPI)
- [ ] Создан Dockerfile для Train Worker (Python + scikit-learn)
- [ ] Создан Dockerfile для Artifact Service (Python + FastAPI)
- [ ] Созданы файлы .dockerignore для каждого сервиса
- [ ] Образы оптимизированы (slim base, кэширование слоёв)
- [ ] Добавлены HEALTHCHECK инструкции
- [ ] Контейнеры запускаются от непривилегированного пользователя

