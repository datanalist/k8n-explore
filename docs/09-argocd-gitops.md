# 09. ArgoCD и GitOps

## Содержание
- [Что такое GitOps?](#что-такое-gitops)
- [ArgoCD: обзор](#argocd-обзор)
- [Установка ArgoCD](#установка-argocd)
- [Настройка ArgoCD](#настройка-argocd)
- [Application манифесты](#application-манифесты)
- [App of Apps паттерн](#app-of-apps-паттерн)
- [Sync политики](#sync-политики)
- [Работа с ArgoCD](#работа-с-argocd)
- [Rollback и история](#rollback-и-история)
- [Best Practices](#best-practices)

---

## Что такое GitOps?

**GitOps** — это практика использования Git как единственного источника истины для декларативной инфраструктуры и приложений.

### Принципы GitOps

1. **Декларативность** — желаемое состояние описано декларативно (YAML)
2. **Версионирование** — всё хранится в Git
3. **Автоматизация** — изменения применяются автоматически
4. **Непрерывная сверка** — система постоянно сравнивает желаемое и фактическое состояние

### Push vs Pull модели

```
┌─────────────────────────────────────────────────────────────────────┐
│                          PUSH Model (CI/CD)                          │
│                                                                     │
│  Developer → Git → CI/CD Pipeline → kubectl apply → Kubernetes      │
│                          ↑                                          │
│                     Credentials                                     │
│                  (доступ к кластеру)                                │
│                                                                     │
│  Проблемы:                                                          │
│  • CI/CD имеет доступ к кластеру                                   │
│  • Состояние может разойтись                                        │
│  • Нет автоматической сверки                                        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                         PULL Model (GitOps)                          │
│                                                                     │
│  Developer → Git ←──── ArgoCD (в кластере) → Kubernetes             │
│                    ↑                                                │
│              периодически                                           │
│               проверяет                                             │
│                                                                     │
│  Преимущества:                                                      │
│  • CI/CD не имеет доступа к кластеру                               │
│  • Автоматическая сверка и восстановление                          │
│  • Git — источник истины                                           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### GitOps Workflow

```
┌─────────────────────────────────────────────────────────────────────┐
│                        GitOps Workflow                               │
│                                                                     │
│  1. Developer пушит код                                             │
│         │                                                           │
│         ▼                                                           │
│  2. CI собирает образ и пушит в registry                           │
│         │                                                           │
│         ▼                                                           │
│  3. CI обновляет image tag в Helm values                           │
│         │                                                           │
│         ▼                                                           │
│  4. ArgoCD обнаруживает изменение в Git                            │
│         │                                                           │
│         ▼                                                           │
│  5. ArgoCD применяет изменения в кластер                           │
│         │                                                           │
│         ▼                                                           │
│  6. Приложение обновлено! 🚀                                        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## ArgoCD: обзор

**ArgoCD** — это декларативный GitOps инструмент для Kubernetes.

### Основные возможности

| Возможность | Описание |
|-------------|----------|
| Автоматическая синхронизация | Применяет изменения из Git автоматически |
| UI | Веб-интерфейс для визуализации |
| CLI | Командная строка |
| Rollback | Откат к любой версии |
| Health status | Отслеживание здоровья приложений |
| SSO | Интеграция с OIDC/LDAP |
| RBAC | Разграничение прав |
| Webhooks | Немедленная синхронизация при push |
| Multi-cluster | Управление несколькими кластерами |

### Архитектура ArgoCD

```
┌─────────────────────────────────────────────────────────────────────┐
│                        ArgoCD Architecture                           │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                      argocd namespace                        │   │
│  │                                                              │   │
│  │  ┌──────────────┐   ┌──────────────┐   ┌────────────────┐  │   │
│  │  │  API Server  │   │ Repo Server  │   │ Application    │  │   │
│  │  │  (UI + API)  │   │ (Git clone)  │   │ Controller     │  │   │
│  │  └──────────────┘   └──────────────┘   └────────────────┘  │   │
│  │         │                  │                    │           │   │
│  │         │                  │                    │           │   │
│  │         ▼                  ▼                    ▼           │   │
│  │  ┌──────────────┐   ┌──────────────┐   ┌────────────────┐  │   │
│  │  │    Redis     │   │  Git Repos   │   │   K8s API      │  │   │
│  │  │   (cache)    │   │              │   │                │  │   │
│  │  └──────────────┘   └──────────────┘   └────────────────┘  │   │
│  │                                                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Компоненты

| Компонент | Описание |
|-----------|----------|
| **API Server** | REST API + gRPC + Web UI |
| **Repo Server** | Клонирует Git репозитории, генерирует манифесты |
| **Application Controller** | Следит за состоянием, применяет изменения |
| **Redis** | Кэширование |
| **Dex** | SSO (опционально) |

---

## Установка ArgoCD

### Через kubectl

```bash
# Создание namespace
kubectl create namespace argocd

# Установка ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Проверка
kubectl get pods -n argocd
```

### Через Helm (рекомендуется)

```bash
# Добавление репозитория
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

# Установка
helm install argocd argo/argo-cd \
  --namespace argocd \
  --create-namespace \
  --set server.service.type=LoadBalancer \
  --set configs.params."server\.insecure"=true  # Для dev
```

### Получение пароля admin

```bash
# Пароль хранится в secret
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d

# Логин: admin
```

### Доступ к UI

```bash
# Через port-forward
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Открыть https://localhost:8080
```

### Установка CLI

```bash
# macOS
brew install argocd

# Linux
curl -sSL -o argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x argocd
sudo mv argocd /usr/local/bin/

# Логин
argocd login localhost:8080
```

---

## Настройка ArgoCD

### Подключение Git репозитория

#### Через UI

1. Settings → Repositories → Connect Repo
2. Выбрать метод (HTTPS, SSH)
3. Указать URL и credentials

#### Через CLI

```bash
# HTTPS с токеном
argocd repo add https://github.com/username/ml-platform.git \
  --username git \
  --password $GITHUB_TOKEN

# SSH
argocd repo add git@github.com:username/ml-platform.git \
  --ssh-private-key-path ~/.ssh/id_rsa
```

#### Через манифест

```yaml
# k8s/argocd/repository.yaml
apiVersion: v1
kind: Secret
metadata:
  name: ml-platform-repo
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  type: git
  url: https://github.com/username/ml-platform.git
  username: git
  password: ghp_xxxxxxxxxxxx  # GitHub PAT
```

### Создание Project

**Project** — это способ группировки приложений и ограничения их прав.

```yaml
# k8s/argocd/project.yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: ml-platform
  namespace: argocd
spec:
  description: ML Experiments Platform
  
  # Разрешённые репозитории
  sourceRepos:
    - https://github.com/username/ml-platform.git
  
  # Разрешённые кластеры и namespaces
  destinations:
    - namespace: ml-platform
      server: https://kubernetes.default.svc
    - namespace: ml-platform-staging
      server: https://kubernetes.default.svc
  
  # Разрешённые типы ресурсов
  clusterResourceWhitelist:
    - group: ''
      kind: Namespace
  
  namespaceResourceWhitelist:
    - group: '*'
      kind: '*'
  
  # Роли
  roles:
    - name: developer
      description: Developer access
      policies:
        - p, proj:ml-platform:developer, applications, get, ml-platform/*, allow
        - p, proj:ml-platform:developer, applications, sync, ml-platform/*, allow
      groups:
        - ml-platform-developers
```

---

## Application манифесты

### Структура Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: app-name
  namespace: argocd
spec:
  project: default
  
  source:
    repoURL: https://github.com/user/repo.git
    targetRevision: main
    path: helm/chart
    
    # Для Helm
    helm:
      valueFiles:
        - values.yaml
        - values-prod.yaml
      parameters:
        - name: image.tag
          value: "1.0.0"
  
  destination:
    server: https://kubernetes.default.svc
    namespace: app-namespace
  
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### Application для BFF

```yaml
# k8s/argocd/app-bff.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ml-platform-bff
  namespace: argocd
  labels:
    app.kubernetes.io/part-of: ml-platform
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: ml-platform
  
  source:
    repoURL: https://github.com/username/ml-platform.git
    targetRevision: main
    path: helm/bff
    
    helm:
      releaseName: bff
      valueFiles:
        - values.yaml
        - values-prod.yaml
      # Переопределение значений
      parameters:
        - name: image.tag
          value: "latest"
  
  destination:
    server: https://kubernetes.default.svc
    namespace: ml-platform
  
  syncPolicy:
    automated:
      prune: true           # Удалять ресурсы, которых нет в Git
      selfHeal: true        # Восстанавливать при ручных изменениях
      allowEmpty: false     # Не синхронизировать если нет ресурсов
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
      - PruneLast=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
  
  # Проверки здоровья
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas  # Игнорировать replicas (HPA управляет)
```

### Application для Frontend

```yaml
# k8s/argocd/app-frontend.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ml-platform-frontend
  namespace: argocd
  labels:
    app.kubernetes.io/part-of: ml-platform
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: ml-platform
  
  source:
    repoURL: https://github.com/username/ml-platform.git
    targetRevision: main
    path: helm/frontend
    
    helm:
      releaseName: frontend
      valueFiles:
        - values.yaml
        - values-prod.yaml
  
  destination:
    server: https://kubernetes.default.svc
    namespace: ml-platform
  
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

### Application для Train Worker

```yaml
# k8s/argocd/app-train-worker.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ml-platform-train-worker
  namespace: argocd
  labels:
    app.kubernetes.io/part-of: ml-platform
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: ml-platform
  
  source:
    repoURL: https://github.com/username/ml-platform.git
    targetRevision: main
    path: helm/train-worker
    
    helm:
      releaseName: train-worker
      valueFiles:
        - values.yaml
        - values-prod.yaml
  
  destination:
    server: https://kubernetes.default.svc
    namespace: ml-platform
  
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
  
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas  # HPA управляет репликами
```

---

## App of Apps паттерн

**App of Apps** — паттерн, при котором одно "родительское" Application управляет другими Applications.

### Преимущества

- Одна точка входа для всей платформы
- Декларативное управление Applications
- Версионирование Applications в Git

### Структура

```
k8s/argocd/
├── project.yaml           # Project
├── root-app.yaml          # App of Apps (root)
└── apps/
    ├── frontend.yaml
    ├── bff.yaml
    ├── train-worker.yaml
    ├── artifact-service.yaml
    ├── kafka.yaml
    ├── prometheus.yaml
    └── grafana.yaml
```

### Root Application

```yaml
# k8s/argocd/root-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ml-platform
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: ml-platform
  
  source:
    repoURL: https://github.com/username/ml-platform.git
    targetRevision: main
    path: k8s/argocd/apps  # Директория с Application манифестами
  
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### Child Applications

```yaml
# k8s/argocd/apps/bff.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: bff
  namespace: argocd
  labels:
    app.kubernetes.io/part-of: ml-platform
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: ml-platform
  source:
    repoURL: https://github.com/username/ml-platform.git
    targetRevision: main
    path: helm/bff
    helm:
      valueFiles:
        - values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: ml-platform
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### Диаграмма App of Apps

```
┌─────────────────────────────────────────────────────────────────────┐
│                       App of Apps Pattern                            │
│                                                                     │
│                     ┌──────────────────┐                            │
│                     │   ml-platform    │                            │
│                     │   (Root App)     │                            │
│                     └────────┬─────────┘                            │
│                              │                                      │
│          ┌───────────────────┼───────────────────┐                  │
│          │                   │                   │                  │
│          ▼                   ▼                   ▼                  │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐           │
│  │   frontend   │   │     bff      │   │ train-worker │           │
│  │  (App)       │   │   (App)      │   │   (App)      │           │
│  └──────┬───────┘   └──────┬───────┘   └──────┬───────┘           │
│         │                  │                  │                    │
│         ▼                  ▼                  ▼                    │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐           │
│  │ Deployment   │   │ Deployment   │   │ Deployment   │           │
│  │ Service      │   │ Service      │   │ HPA          │           │
│  │ Ingress      │   │ ConfigMap    │   │ ConfigMap    │           │
│  │ ...          │   │ ...          │   │ ...          │           │
│  └──────────────┘   └──────────────┘   └──────────────┘           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Sync политики

### Automated Sync

```yaml
syncPolicy:
  automated:
    prune: true        # Удалять ресурсы, отсутствующие в Git
    selfHeal: true     # Восстанавливать при ручных изменениях
    allowEmpty: false  # Не синхронизировать пустые приложения
```

### Sync Options

```yaml
syncPolicy:
  syncOptions:
    # Создать namespace если не существует
    - CreateNamespace=true
    
    # Валидация манифестов (отключить для CRDs)
    - Validate=false
    
    # Применить манифесты на стороне сервера
    - ServerSideApply=true
    
    # Политика удаления зависимых ресурсов
    - PrunePropagationPolicy=foreground
    
    # Удалять в последнюю очередь
    - PruneLast=true
    
    # Заменять вместо patch (для immutable fields)
    - Replace=true
```

### Retry Policy

```yaml
syncPolicy:
  retry:
    limit: 5              # Количество попыток
    backoff:
      duration: 5s        # Начальная задержка
      factor: 2           # Множитель
      maxDuration: 3m     # Максимальная задержка
```

### Sync Waves

Управление порядком деплоя:

```yaml
# Сначала namespace
apiVersion: v1
kind: Namespace
metadata:
  name: ml-platform
  annotations:
    argocd.argoproj.io/sync-wave: "-1"  # Отрицательные — раньше

---
# Потом ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: config
  annotations:
    argocd.argoproj.io/sync-wave: "0"

---
# Потом Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
  annotations:
    argocd.argoproj.io/sync-wave: "1"  # Положительные — позже
```

### Hooks

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
  annotations:
    argocd.argoproj.io/hook: PreSync       # Выполнить до синхронизации
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
spec:
  template:
    spec:
      containers:
        - name: migrate
          image: myapp:latest
          command: ["python", "manage.py", "migrate"]
      restartPolicy: Never
```

Доступные hooks:
- `PreSync` — до синхронизации
- `Sync` — во время синхронизации  
- `PostSync` — после синхронизации
- `SyncFail` — при ошибке синхронизации
- `Skip` — пропустить ресурс

---

## Работа с ArgoCD

### CLI команды

```bash
# Логин
argocd login localhost:8080

# Список приложений
argocd app list

# Статус приложения
argocd app get ml-platform-bff

# Синхронизация
argocd app sync ml-platform-bff

# Синхронизация с prune
argocd app sync ml-platform-bff --prune

# Принудительная синхронизация
argocd app sync ml-platform-bff --force

# Откат
argocd app rollback ml-platform-bff 1

# История
argocd app history ml-platform-bff

# Удаление приложения
argocd app delete ml-platform-bff

# Diff (показать изменения)
argocd app diff ml-platform-bff

# Логи
argocd app logs ml-platform-bff

# Обновить revision
argocd app set ml-platform-bff --revision develop
```

### Управление через UI

```
┌─────────────────────────────────────────────────────────────────────┐
│                        ArgoCD Web UI                                 │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐ │
│  │                     Applications                               │ │
│  ├───────────────────────────────────────────────────────────────┤ │
│  │ ✅ ml-platform          Synced    Healthy                     │ │
│  │ ✅ ml-platform-bff      Synced    Healthy                     │ │
│  │ ⚠️  ml-platform-worker  OutOfSync Degraded                    │ │
│  │ ✅ ml-platform-frontend Synced    Healthy                     │ │
│  └───────────────────────────────────────────────────────────────┘ │
│                                                                     │
│  Статусы:                                                          │
│  • Synced — Git соответствует кластеру                            │
│  • OutOfSync — есть изменения в Git                               │
│  • Healthy — все ресурсы работают                                 │
│  • Degraded — есть проблемы                                       │
│  • Progressing — идёт деплой                                      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Webhook для немедленной синхронизации

Настройте webhook в GitHub для триггера синхронизации при push:

```bash
# URL webhook
https://argocd.example.com/api/webhook

# Secret (настраивается в ArgoCD)
argocd-webhook-secret
```

В GitHub: Settings → Webhooks → Add webhook

---

## Rollback и история

### Просмотр истории

```bash
argocd app history ml-platform-bff

# Вывод:
# ID  DATE                           REVISION
# 0   2024-01-15 10:30:00 +0000 UTC  abc1234
# 1   2024-01-15 11:00:00 +0000 UTC  def5678
# 2   2024-01-15 12:00:00 +0000 UTC  ghi9012
```

### Откат

```bash
# Откат к конкретной ревизии
argocd app rollback ml-platform-bff 1

# Откат к конкретному коммиту
argocd app set ml-platform-bff --revision abc1234
argocd app sync ml-platform-bff
```

### Через UI

1. Открыть приложение
2. History and Rollback
3. Выбрать ревизию
4. Нажать Rollback

---

## Best Practices

### 1. Используйте App of Apps

```yaml
# Один root application управляет всеми
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ml-platform-root
spec:
  source:
    path: k8s/argocd/apps
```

### 2. Разделяйте config и code репозитории

```
# Repo 1: Application code
ml-platform/
├── services/
└── Dockerfile

# Repo 2: GitOps config
ml-platform-gitops/
├── helm/
└── k8s/
```

### 3. Используйте Projects для изоляции

```yaml
# Ограничение по namespace
destinations:
  - namespace: ml-platform
    server: https://kubernetes.default.svc
```

### 4. Настройте уведомления

```yaml
# Через ArgoCD Notifications
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  annotations:
    notifications.argoproj.io/subscribe.on-sync-succeeded.slack: ml-platform-deployments
```

### 5. Игнорируйте автоматические изменения

```yaml
ignoreDifferences:
  - group: apps
    kind: Deployment
    jsonPointers:
      - /spec/replicas  # HPA изменяет
```

### 6. Используйте sync waves для зависимостей

```yaml
# Database first
annotations:
  argocd.argoproj.io/sync-wave: "-1"

# Then application
annotations:
  argocd.argoproj.io/sync-wave: "0"
```

---

## Итоговая структура ArgoCD

```
k8s/argocd/
├── project.yaml                    # AppProject
├── root-app.yaml                   # Root Application
├── repository-secret.yaml          # Git credentials
└── apps/
    ├── namespace.yaml              # Namespace Application
    ├── frontend.yaml               # Frontend Application
    ├── bff.yaml                    # BFF Application
    ├── train-worker.yaml           # Train Worker Application
    ├── artifact-service.yaml       # Artifact Service Application
    ├── kafka.yaml                  # Kafka Application
    ├── prometheus.yaml             # Prometheus Application
    └── grafana.yaml                # Grafana Application
```

---

## Следующие шаги

GitOps настроен! Теперь настроим безопасное хранение секретов:

➡️ [10. Vault Secrets](./10-vault-secrets.md)

---

## Чеклист

- [ ] Установлен ArgoCD в кластере
- [ ] Подключен Git репозиторий
- [ ] Создан AppProject для ML Platform
- [ ] Созданы Application манифесты для всех сервисов
- [ ] Настроен App of Apps паттерн
- [ ] Настроена автоматическая синхронизация
- [ ] Проверен rollback
- [ ] Настроен webhook для GitHub (опционально)
- [ ] ArgoCD UI доступен и показывает все приложения

