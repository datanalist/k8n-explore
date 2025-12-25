# 15. Финальная документация и инструкция по запуску

## Содержание
- [Описание проекта](#описание-проекта)
- [Архитектура](#архитектура)
- [Требования](#требования)
- [Быстрый старт](#быстрый-старт)
- [Инструкция по развёртыванию](#инструкция-по-развёртыванию)
- [Использование платформы](#использование-платформы)
- [Покрытие требований курса](#покрытие-требований-курса)
- [Troubleshooting](#troubleshooting)
- [Участники проекта](#участники-проекта)

---

## Описание проекта

### ML Experiments Platform

Платформа для проведения ML-экспериментов (задача регрессии) с использованием scikit-learn. Позволяет:

- 📤 Загружать датасеты (CSV)
- 🤖 Выбирать модели регрессии (LinearRegression, Ridge, RandomForest, и др.)
- ⚙️ Настраивать гиперпараметры
- 🚀 Запускать обучение в облаке
- 📊 Получать артефакты (обученная модель, PDF-отчёт с метриками)

### Технологический стек

| Категория | Технологии |
|-----------|------------|
| **Frontend** | React, TypeScript, Vite |
| **Backend** | Python, FastAPI, SQLAlchemy |
| **ML** | scikit-learn, pandas, numpy |
| **Database** | PostgreSQL |
| **Message Broker** | Apache Kafka |
| **Storage** | AWS S3 |
| **Container** | Docker, containerd |
| **Orchestration** | Kubernetes |
| **Package Manager** | Helm |
| **CI/CD** | GitHub Actions |
| **GitOps** | ArgoCD |
| **Secrets** | HashiCorp Vault |
| **Monitoring** | Prometheus, Grafana |
| **Logging** | Loki, Promtail |
| **Chaos Engineering** | Chaos Mesh |

---

## Архитектура

### Высокоуровневая диаграмма

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              KUBERNETES CLUSTER                              │
│                                                                             │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────────────────────┐   │
│  │   Frontend  │────▶│     BFF     │────▶│        PostgreSQL           │   │
│  │   (React)   │     │  (FastAPI)  │     │                             │   │
│  └─────────────┘     └──────┬──────┘     └─────────────────────────────┘   │
│                             │                                               │
│                             ▼                                               │
│                      ┌─────────────┐                                        │
│                      │    Kafka    │                                        │
│                      └──────┬──────┘                                        │
│                             │                                               │
│              ┌──────────────┼──────────────┐                               │
│              ▼              ▼              ▼                                │
│       ┌───────────┐  ┌───────────┐  ┌───────────┐                          │
│       │  Worker 1 │  │  Worker 2 │  │  Worker N │   ← HPA                  │
│       └─────┬─────┘  └─────┬─────┘  └─────┬─────┘                          │
│             └──────────────┼──────────────┘                                │
│                            ▼                                                │
│                   ┌─────────────────┐         ┌─────────────┐              │
│                   │ Artifact Service│────────▶│   AWS S3    │              │
│                   └─────────────────┘         └─────────────┘              │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Infrastructure: ArgoCD │ Vault │ Prometheus │ Grafana │ Chaos Mesh  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Компоненты

| Компонент | Порт | Описание |
|-----------|------|----------|
| Frontend | 80 | React SPA |
| BFF | 8000 | API Gateway |
| Train Worker | - | Обучение моделей (consumer) |
| Artifact Service | 8001 | Управление файлами в S3 |
| PostgreSQL | 5432 | База данных |
| Kafka | 9092 | Очередь сообщений |
| Prometheus | 9090 | Сбор метрик |
| Grafana | 3000 | Визуализация |
| ArgoCD | 8080 | GitOps |
| Vault | 8200 | Управление секретами |

---

## Требования

### Предустановленное ПО

- **kubectl** >= 1.28
- **Helm** >= 3.12
- **Docker** >= 24.0 (для локальной разработки)
- **Git** >= 2.40
- **Python** >= 3.11 (для локальной разработки)
- **Node.js** >= 20 (для локальной разработки)

### Внешние сервисы

- Kubernetes кластер (учебный или cloud)
- PostgreSQL база данных (предоставлена)
- AWS S3 bucket (или доступ к S3)
- GitHub репозиторий

---

## Быстрый старт

### 1. Клонирование репозитория

```bash
git clone https://github.com/username/ml-platform.git
cd ml-platform
```

### 2. Локальная разработка (Docker Compose)

```bash
# Копирование переменных окружения
cp .env.example .env
# Отредактируйте .env и укажите ваши значения

# Запуск всех сервисов
docker-compose up -d

# Проверка статуса
docker-compose ps

# Открыть в браузере
# Frontend: http://localhost:3000
# BFF API: http://localhost:8000/docs
# Kafka UI: http://localhost:8080
```

### 3. Развёртывание в Kubernetes

```bash
# Подключение к кластеру
kubectl config use-context your-cluster

# Создание namespace
kubectl create namespace ml-platform

# Установка через Helm
helm upgrade --install ml-platform ./helm/ml-platform \
  --namespace ml-platform \
  --create-namespace \
  -f ./helm/ml-platform/values-prod.yaml

# Проверка
kubectl get pods -n ml-platform
```

---

## Инструкция по развёртыванию

### Шаг 1: Подготовка инфраструктуры

```bash
# 1.1 Установка Ingress Controller
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace

# 1.2 Установка Cert-Manager (для HTTPS)
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set installCRDs=true
```

### Шаг 2: Установка Vault

```bash
# 2.1 Установка Vault
helm repo add hashicorp https://helm.releases.hashicorp.com
helm install vault hashicorp/vault \
  --namespace vault --create-namespace \
  --set "server.dev.enabled=true"

# 2.2 Настройка секретов (см. docs/10-vault-secrets.md)
kubectl exec -it vault-0 -n vault -- vault kv put ml-platform/bff \
  database_url="postgresql://..." \
  jwt_secret="$(openssl rand -base64 64)"
```

### Шаг 3: Установка External Secrets Operator

```bash
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets \
  --namespace external-secrets --create-namespace

# Создание SecretStore
kubectl apply -f k8s/external-secrets/secret-store.yaml
```

### Шаг 4: Установка Kafka

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install kafka bitnami/kafka \
  --namespace ml-platform \
  -f helm/kafka-values.yaml
```

### Шаг 5: Установка мониторинга

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  -f helm/prometheus-values.yaml
```

### Шаг 6: Установка ArgoCD

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd \
  --namespace argocd --create-namespace

# Применение Root Application
kubectl apply -f k8s/argocd/root-app.yaml
```

### Шаг 7: Установка Chaos Mesh

```bash
helm repo add chaos-mesh https://charts.chaos-mesh.org
helm install chaos-mesh chaos-mesh/chaos-mesh \
  --namespace chaos-mesh --create-namespace \
  --set chaosDaemon.runtime=containerd
```

### Шаг 8: Деплой приложения

```bash
# Вариант A: Через Helm напрямую
helm upgrade --install ml-platform ./helm/ml-platform \
  --namespace ml-platform \
  -f ./helm/ml-platform/values-prod.yaml

# Вариант B: Через ArgoCD (рекомендуется)
# ArgoCD автоматически задеплоит приложение после шага 6
```

### Проверка развёртывания

```bash
# Все поды должны быть Running
kubectl get pods -n ml-platform

# Проверка сервисов
kubectl get svc -n ml-platform

# Проверка ingress
kubectl get ingress -n ml-platform

# Логи
kubectl logs -l app=bff -n ml-platform
```

---

## Использование платформы

### API Endpoints

| Метод | Endpoint | Описание |
|-------|----------|----------|
| POST | `/api/auth/register` | Регистрация |
| POST | `/api/auth/login` | Вход |
| GET | `/api/datasets` | Список датасетов |
| POST | `/api/datasets` | Загрузка датасета |
| GET | `/api/experiments` | Список экспериментов |
| POST | `/api/experiments` | Создание эксперимента |
| GET | `/api/experiments/{id}` | Детали эксперимента |
| GET | `/api/experiments/{id}/artifacts` | Скачивание артефактов |

### Пример использования

```bash
# 1. Регистрация
curl -X POST http://api.ml-platform.example.com/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "password123"}'

# 2. Вход
TOKEN=$(curl -X POST http://api.ml-platform.example.com/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "password123"}' \
  | jq -r '.access_token')

# 3. Загрузка датасета
curl -X POST http://api.ml-platform.example.com/api/datasets \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@data.csv" \
  -F "name=My Dataset"

# 4. Создание эксперимента
curl -X POST http://api.ml-platform.example.com/api/experiments \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "dataset_id": "uuid-from-step-3",
    "model_type": "RandomForestRegressor",
    "hyperparameters": {
      "n_estimators": 100,
      "max_depth": 10
    }
  }'

# 5. Проверка статуса
curl http://api.ml-platform.example.com/api/experiments/{id} \
  -H "Authorization: Bearer $TOKEN"

# 6. Скачивание артефактов
curl http://api.ml-platform.example.com/api/experiments/{id}/artifacts/model \
  -H "Authorization: Bearer $TOKEN" \
  -o model.pkl
```

---

## Покрытие требований курса

| Требование | Реализация | Документация |
|------------|------------|--------------|
| ✅ Несколько микросервисов (≥3) | Frontend, BFF, Train Worker, Artifact Service | [01-overview](./01-project-overview.md) |
| ✅ Развёртывание через Helm | Helm charts для всех сервисов + umbrella chart | [06-helm](./06-helm-charts.md) |
| ✅ GitOps (ArgoCD) | ArgoCD + App of Apps pattern | [09-argocd](./09-argocd-gitops.md) |
| ✅ CI/CD pipeline | GitHub Actions: lint, test, build, push | [08-cicd](./08-github-actions-cicd.md) |
| ✅ Секреты через Vault | HashiCorp Vault + External Secrets | [10-vault](./10-vault-secrets.md) |
| ✅ Безопасность (HTTPS, JWT, RBAC) | Cert-manager, JWT auth, K8s RBAC | [11-security](./11-security-https-jwt.md) |
| ✅ HPA, Probes, Retry | HPA для Train Worker, liveness/readiness | [07-configs](./07-kubernetes-configs.md) |
| ✅ Chaos Engineering | Chaos Mesh: pod-kill, network delay | [14-chaos](./14-chaos-engineering.md) |
| ✅ Pub/Sub (Kafka) | Apache Kafka для задач обучения | [12-kafka](./12-kafka-setup.md) |
| ✅ Мониторинг (Prometheus/Grafana) | Метрики, дашборды, алерты | [13-monitoring](./13-monitoring-prometheus-grafana.md) |
| ✅ Документация | 15 файлов подробной документации | Вы здесь! |

---

## Troubleshooting

### Pod не запускается (CrashLoopBackOff)

```bash
# Проверка логов
kubectl logs <pod-name> -n ml-platform

# Проверка событий
kubectl describe pod <pod-name> -n ml-platform

# Частые причины:
# - Неправильные переменные окружения
# - Секреты не синхронизированы
# - Недостаточно ресурсов
```

### Секреты не синхронизируются

```bash
# Проверка External Secret
kubectl get externalsecret -n ml-platform
kubectl describe externalsecret <name> -n ml-platform

# Проверка SecretStore
kubectl get secretstore -n ml-platform
kubectl describe secretstore vault-backend -n ml-platform
```

### ArgoCD показывает OutOfSync

```bash
# Проверка diff
argocd app diff <app-name>

# Принудительная синхронизация
argocd app sync <app-name> --force

# Проверка Helm values
helm template ./helm/ml-platform | kubectl diff -f -
```

### Kafka consumer lag растёт

```bash
# Проверка consumer group
kubectl exec -it kafka-0 -n ml-platform -- \
  kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group train-workers

# Масштабирование workers
kubectl scale deployment train-worker -n ml-platform --replicas=5
```

### Высокая задержка API

```bash
# Проверка метрик в Grafana
# Dashboard: ML Platform Overview

# Проверка ресурсов
kubectl top pods -n ml-platform

# Проверка HPA
kubectl get hpa -n ml-platform
```

---

## Команды для быстрого доступа

```bash
# Алиасы (добавьте в ~/.bashrc)
alias k="kubectl"
alias kgp="kubectl get pods"
alias kgs="kubectl get svc"
alias kl="kubectl logs"

# Переключение на namespace ml-platform
kubectl config set-context --current --namespace=ml-platform

# Просмотр всех ресурсов
kubectl get all -n ml-platform

# Port forwards
kubectl port-forward svc/prometheus-grafana -n monitoring 3000:80 &
kubectl port-forward svc/argocd-server -n argocd 8080:443 &
kubectl port-forward svc/vault -n vault 8200:8200 &
kubectl port-forward svc/chaos-dashboard -n chaos-mesh 2333:2333 &
```

---

## Участники проекта

| Роль | Имя | Ответственность |
|------|-----|-----------------|
| **Lead Developer** | [Ваше имя] | Архитектура, код, документация |
| **Reviewer** | [Преподаватель] | Code review, оценка |

---

## Ссылки

### Документация проекта
- [01. Обзор проекта](./01-project-overview.md)
- [02. Структура репозитория](./02-repository-structure.md)
- [03. Docker](./03-docker-basics.md)
- [04. Docker Compose](./04-docker-compose-local.md)
- [05. Kubernetes](./05-kubernetes-basics.md)
- [06. Helm](./06-helm-charts.md)
- [07. K8s Configs](./07-kubernetes-configs.md)
- [08. CI/CD](./08-github-actions-cicd.md)
- [09. ArgoCD](./09-argocd-gitops.md)
- [10. Vault](./10-vault-secrets.md)
- [11. Security](./11-security-https-jwt.md)
- [12. Kafka](./12-kafka-setup.md)
- [13. Monitoring](./13-monitoring-prometheus-grafana.md)
- [14. Chaos Engineering](./14-chaos-engineering.md)

### Внешние ресурсы
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Helm Documentation](https://helm.sh/docs/)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [Vault Documentation](https://developer.hashicorp.com/vault/docs)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Chaos Mesh Documentation](https://chaos-mesh.org/docs/)

---

## Лицензия

MIT License

---

**🎉 Поздравляем! Вы завершили изучение документации ML Experiments Platform!**

