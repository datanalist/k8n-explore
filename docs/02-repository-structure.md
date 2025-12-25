# 02. Структура репозитория

## Содержание
- [Обзор структуры](#обзор-структуры)
- [Детальное описание директорий](#детальное-описание-директорий)
- [Файлы конфигурации](#файлы-конфигурации)
- [Организация микросервисов](#организация-микросервисов)
- [Helm-чарты](#helm-чарты)
- [CI/CD конфигурация](#cicd-конфигурация)
- [Создание структуры](#создание-структуры)

---

## Обзор структуры

Проект организован по принципу **монорепозитория** (monorepo) — все микросервисы и инфраструктурный код хранятся в одном Git-репозитории.

### Почему монорепозиторий?

| Преимущество | Описание |
|--------------|----------|
| Атомарные изменения | Изменения в нескольких сервисах в одном коммите |
| Единая версионность | Легко отследить, какие версии сервисов совместимы |
| Переиспользование кода | Общие библиотеки без публикации в npm/pypi |
| Простота CI/CD | Один pipeline для всего проекта |

### Общая структура

```
ml-experiments-platform/
│
├── .github/                    # GitHub-специфичные файлы
│   └── workflows/              # CI/CD pipelines
│
├── docs/                       # Документация (вы здесь!)
│
├── services/                   # Исходный код микросервисов
│   ├── frontend/               # React SPA
│   ├── bff/                    # Backend For Frontend (FastAPI)
│   ├── train-worker/           # ML Worker
│   └── artifact-service/       # Сервис артефактов
│
├── helm/                       # Helm-чарты для Kubernetes
│   ├── ml-platform/            # Umbrella chart (всё вместе)
│   ├── frontend/               # Chart для Frontend
│   ├── bff/                    # Chart для BFF
│   ├── train-worker/           # Chart для Worker
│   └── artifact-service/       # Chart для Artifact Service
│
├── k8s/                        # Kubernetes манифесты (не Helm)
│   ├── argocd/                 # ArgoCD Applications
│   └── base/                   # Общие ресурсы
│
├── scripts/                    # Вспомогательные скрипты
│
├── docker-compose.yml          # Локальная разработка
├── docker-compose.dev.yml      # Дополнительные сервисы для dev
├── .gitignore                  # Игнорируемые файлы
├── .env.example                # Пример переменных окружения
└── README.md                   # Главный README
```

---

## Детальное описание директорий

### `.github/workflows/` — CI/CD Pipelines

Здесь хранятся YAML-файлы для GitHub Actions — системы автоматизации GitHub.

```
.github/
└── workflows/
    ├── ci.yml                  # Основной CI pipeline (тесты, линтинг)
    ├── build-frontend.yml      # Сборка и пуш образа Frontend
    ├── build-bff.yml           # Сборка и пуш образа BFF
    ├── build-train-worker.yml  # Сборка и пуш образа Train Worker
    ├── build-artifact-service.yml # Сборка и пуш образа Artifact Service
    └── release.yml             # Создание релизов
```

**Что делает каждый workflow:**

| Файл | Триггер | Действия |
|------|---------|----------|
| `ci.yml` | Push в любую ветку | Запуск тестов, линтинг, проверка типов |
| `build-*.yml` | Push в `main` | Сборка Docker-образа, публикация в registry |
| `release.yml` | Создание тега | Создание GitHub Release |

---

### `docs/` — Документация

Вся документация проекта в формате Markdown.

```
docs/
├── 01-project-overview.md          # Обзор проекта
├── 02-repository-structure.md      # Этот файл
├── 03-docker-basics.md             # Docker и Dockerfile
├── 04-docker-compose-local.md      # Локальная разработка
├── 05-kubernetes-basics.md         # Основы Kubernetes
├── 06-helm-charts.md               # Создание Helm-чартов
├── 07-kubernetes-configs.md        # ConfigMaps, HPA, Probes
├── 08-github-actions-cicd.md       # CI/CD Pipeline
├── 09-argocd-gitops.md             # GitOps с ArgoCD
├── 10-vault-secrets.md             # HashiCorp Vault
├── 11-security-https-jwt.md        # Безопасность
├── 12-kafka-setup.md               # Apache Kafka
├── 13-monitoring-prometheus-grafana.md # Мониторинг
├── 14-chaos-engineering.md         # Chaos Mesh
├── 15-final-documentation.md       # Итоговая инструкция
└── images/                         # Изображения для документации
    ├── architecture.png
    └── ...
```

---

### `services/` — Исходный код микросервисов

Каждый микросервис в отдельной директории со своей структурой.

#### Frontend (React)

```
services/frontend/
├── public/
│   └── index.html
├── src/
│   ├── components/          # React-компоненты
│   │   ├── common/          # Общие компоненты (Button, Input, etc.)
│   │   ├── dataset/         # Компоненты для работы с датасетами
│   │   ├── experiment/      # Компоненты экспериментов
│   │   └── layout/          # Layout-компоненты (Header, Sidebar)
│   ├── pages/               # Страницы приложения
│   │   ├── Dashboard.tsx
│   │   ├── Datasets.tsx
│   │   ├── Experiments.tsx
│   │   └── ExperimentDetails.tsx
│   ├── api/                 # API-клиент для общения с BFF
│   │   ├── client.ts        # Axios instance
│   │   ├── datasets.ts      # API датасетов
│   │   └── experiments.ts   # API экспериментов
│   ├── hooks/               # Custom React hooks
│   ├── types/               # TypeScript типы
│   ├── utils/               # Утилиты
│   ├── App.tsx              # Главный компонент
│   └── main.tsx             # Точка входа
├── Dockerfile               # Docker-образ для production
├── Dockerfile.dev           # Docker-образ для разработки
├── package.json             # Зависимости npm
├── tsconfig.json            # Конфигурация TypeScript
├── vite.config.ts           # Конфигурация Vite
└── nginx.conf               # Конфигурация nginx для production
```

#### BFF (FastAPI)

```
services/bff/
├── app/
│   ├── api/                 # API endpoints
│   │   ├── __init__.py
│   │   ├── auth.py          # Аутентификация
│   │   ├── datasets.py      # CRUD датасетов
│   │   ├── experiments.py   # CRUD экспериментов
│   │   └── health.py        # Health checks
│   ├── core/                # Конфигурация и настройки
│   │   ├── __init__.py
│   │   ├── config.py        # Настройки приложения
│   │   ├── security.py      # JWT, хеширование паролей
│   │   └── database.py      # Подключение к PostgreSQL
│   ├── models/              # SQLAlchemy модели
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── dataset.py
│   │   └── experiment.py
│   ├── schemas/             # Pydantic схемы (валидация)
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── dataset.py
│   │   └── experiment.py
│   ├── services/            # Бизнес-логика
│   │   ├── __init__.py
│   │   ├── kafka_producer.py
│   │   └── artifact_client.py
│   └── main.py              # Точка входа FastAPI
├── tests/                   # Тесты
│   ├── __init__.py
│   ├── conftest.py          # Pytest fixtures
│   ├── test_auth.py
│   ├── test_datasets.py
│   └── test_experiments.py
├── alembic/                 # Миграции базы данных
│   ├── versions/            # Файлы миграций
│   └── env.py
├── Dockerfile               # Docker-образ
├── requirements.txt         # Python зависимости
├── requirements-dev.txt     # Dev зависимости (pytest, etc.)
├── alembic.ini              # Конфигурация Alembic
└── pyproject.toml           # Конфигурация проекта
```

#### Train Worker (Python)

```
services/train-worker/
├── app/
│   ├── __init__.py
│   ├── main.py              # Точка входа (Kafka consumer)
│   ├── config.py            # Настройки
│   ├── models/              # ML модели
│   │   ├── __init__.py
│   │   ├── base.py          # Базовый класс модели
│   │   ├── linear.py        # LinearRegression, Ridge, Lasso
│   │   ├── tree.py          # RandomForest, GradientBoosting
│   │   └── svm.py           # SVR
│   ├── training/            # Логика обучения
│   │   ├── __init__.py
│   │   ├── trainer.py       # Главный класс тренировки
│   │   ├── preprocessing.py # Подготовка данных
│   │   └── evaluation.py    # Расчёт метрик
│   ├── reports/             # Генерация отчётов
│   │   ├── __init__.py
│   │   └── pdf_generator.py # Создание PDF
│   └── utils/               # Утилиты
│       ├── __init__.py
│       ├── s3_client.py     # Работа с S3
│       └── kafka_client.py  # Kafka consumer
├── tests/
│   └── ...
├── Dockerfile
├── requirements.txt
└── pyproject.toml
```

#### Artifact Service (FastAPI)

```
services/artifact-service/
├── app/
│   ├── api/
│   │   ├── __init__.py
│   │   ├── upload.py        # Загрузка файлов
│   │   ├── download.py      # Скачивание (presigned URLs)
│   │   └── health.py        # Health checks
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   └── s3.py            # S3 клиент
│   └── main.py
├── tests/
│   └── ...
├── Dockerfile
└── requirements.txt
```

---

### `helm/` — Helm-чарты

**Helm** — это пакетный менеджер для Kubernetes. **Chart** — это пакет с шаблонами Kubernetes-манифестов.

```
helm/
├── ml-platform/             # Umbrella chart (объединяет всё)
│   ├── Chart.yaml           # Метаданные чарта
│   ├── values.yaml          # Значения по умолчанию
│   ├── values-dev.yaml      # Значения для dev окружения
│   ├── values-prod.yaml     # Значения для production
│   └── charts/              # Зависимости (подчарты)
│
├── frontend/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── _helpers.tpl     # Вспомогательные функции
│       ├── deployment.yaml  # Deployment
│       ├── service.yaml     # Service
│       ├── ingress.yaml     # Ingress
│       ├── hpa.yaml         # HorizontalPodAutoscaler
│       └── configmap.yaml   # ConfigMap
│
├── bff/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── _helpers.tpl
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── configmap.yaml
│       ├── secret.yaml      # Ссылка на Vault секреты
│       └── hpa.yaml
│
├── train-worker/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── _helpers.tpl
│       ├── deployment.yaml  # Без Service (не принимает трафик)
│       ├── configmap.yaml
│       ├── secret.yaml
│       └── hpa.yaml         # Важно для масштабирования!
│
└── artifact-service/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── _helpers.tpl
        ├── deployment.yaml
        ├── service.yaml
        └── configmap.yaml
```

**Что такое Umbrella Chart?**

Umbrella chart (зонтичный чарт) — это чарт, который объединяет несколько подчартов в единое целое. Позволяет деплоить всё приложение одной командой:

```bash
helm install ml-platform ./helm/ml-platform
```

---

### `k8s/` — Kubernetes манифесты

Манифесты, которые не упакованы в Helm (например, ArgoCD Applications).

```
k8s/
├── argocd/
│   ├── project.yaml         # ArgoCD Project
│   ├── app-frontend.yaml    # Application для Frontend
│   ├── app-bff.yaml         # Application для BFF
│   ├── app-train-worker.yaml
│   ├── app-artifact-service.yaml
│   └── app-of-apps.yaml     # App of Apps паттерн
│
├── base/                    # Общие ресурсы
│   ├── namespace.yaml       # Namespace для проекта
│   └── network-policy.yaml  # Сетевые политики
│
└── external-secrets/        # External Secrets для Vault
    └── secret-store.yaml
```

---

### `scripts/` — Вспомогательные скрипты

```
scripts/
├── setup-local.sh           # Настройка локального окружения
├── run-tests.sh             # Запуск всех тестов
├── build-all.sh             # Сборка всех образов
└── generate-secrets.sh      # Генерация секретов для dev
```

---

## Файлы конфигурации

### `.gitignore`

```gitignore
# Python
__pycache__/
*.py[cod]
.env
.venv/
venv/
*.egg-info/

# Node
node_modules/
dist/
.pnpm-store/

# IDE
.idea/
.vscode/
*.swp

# Docker
.docker/

# Kubernetes
*.kubeconfig

# Secrets (никогда не коммитить!)
*.pem
*.key
secrets/
.env.local
.env.*.local

# OS
.DS_Store
Thumbs.db

# Test coverage
coverage/
htmlcov/
.coverage

# Build artifacts
build/
*.log
```

### `.env.example`

```bash
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/mlplatform

# Kafka
KAFKA_BOOTSTRAP_SERVERS=localhost:9092

# S3
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_S3_BUCKET=ml-experiments-bucket
AWS_REGION=us-east-1

# JWT
JWT_SECRET_KEY=your-super-secret-key-change-in-production
JWT_ALGORITHM=HS256
JWT_EXPIRATION_MINUTES=60

# Services
BFF_URL=http://localhost:8000
ARTIFACT_SERVICE_URL=http://localhost:8001

# Environment
ENVIRONMENT=development
DEBUG=true
```

### `README.md` (корневой)

```markdown
# ML Experiments Platform

Платформа для проведения ML-экспериментов с использованием scikit-learn.

## Быстрый старт

### Локальная разработка

```bash
# Клонирование репозитория
git clone https://github.com/your-username/ml-experiments-platform.git
cd ml-experiments-platform

# Копирование переменных окружения
cp .env.example .env

# Запуск всех сервисов
docker-compose up -d

# Открыть в браузере
open http://localhost:3000
```

### Деплой в Kubernetes

```bash
# Установка через Helm
helm install ml-platform ./helm/ml-platform -f ./helm/ml-platform/values-prod.yaml
```

## Документация

Подробная документация находится в папке [docs/](./docs/).

## Архитектура

[Диаграмма архитектуры]

## Лицензия

MIT
```

---

## Создание структуры

Выполните следующие команды для создания базовой структуры проекта:

```bash
# Создание корневых директорий
mkdir -p ml-experiments-platform/{.github/workflows,docs,services,helm,k8s,scripts}

# Создание структуры сервисов
mkdir -p ml-experiments-platform/services/{frontend,bff,train-worker,artifact-service}

# Frontend
mkdir -p ml-experiments-platform/services/frontend/{public,src/{components,pages,api,hooks,types,utils}}
mkdir -p ml-experiments-platform/services/frontend/src/components/{common,dataset,experiment,layout}

# BFF
mkdir -p ml-experiments-platform/services/bff/{app/{api,core,models,schemas,services},tests,alembic/versions}

# Train Worker
mkdir -p ml-experiments-platform/services/train-worker/{app/{models,training,reports,utils},tests}

# Artifact Service
mkdir -p ml-experiments-platform/services/artifact-service/{app/{api,core},tests}

# Helm charts
mkdir -p ml-experiments-platform/helm/{ml-platform,frontend,bff,train-worker,artifact-service}
for chart in frontend bff train-worker artifact-service; do
    mkdir -p ml-experiments-platform/helm/$chart/templates
done

# Kubernetes manifests
mkdir -p ml-experiments-platform/k8s/{argocd,base,external-secrets}

# Создание базовых файлов
touch ml-experiments-platform/.gitignore
touch ml-experiments-platform/.env.example
touch ml-experiments-platform/README.md
touch ml-experiments-platform/docker-compose.yml
touch ml-experiments-platform/docker-compose.dev.yml
```

---

## Соглашения об именовании

### Файлы и директории

| Элемент | Соглашение | Пример |
|---------|------------|--------|
| Директории | kebab-case | `train-worker`, `artifact-service` |
| Python файлы | snake_case | `kafka_producer.py`, `pdf_generator.py` |
| TypeScript файлы | PascalCase для компонентов | `ExperimentDetails.tsx` |
| TypeScript файлы | camelCase для утилит | `apiClient.ts` |
| Конфигурационные файлы | lowercase | `values.yaml`, `config.py` |

### Docker образы

```
ghcr.io/{owner}/ml-platform-{service}:{version}

Примеры:
ghcr.io/username/ml-platform-frontend:1.0.0
ghcr.io/username/ml-platform-bff:1.0.0
ghcr.io/username/ml-platform-train-worker:1.0.0
ghcr.io/username/ml-platform-artifact-service:1.0.0
```

### Kubernetes ресурсы

```
{service-name}-{resource-type}

Примеры:
frontend-deployment
bff-service
train-worker-hpa
artifact-service-configmap
```

---

## Следующие шаги

Теперь, когда вы понимаете структуру проекта, переходите к:

➡️ [03. Docker Basics](./03-docker-basics.md) — контейнеризация сервисов

---

## Полезные команды

```bash
# Просмотр структуры проекта
tree -L 3 -I 'node_modules|__pycache__|.git'

# Поиск файлов по имени
find . -name "*.py" -type f

# Поиск по содержимому
grep -r "def train" services/
```

