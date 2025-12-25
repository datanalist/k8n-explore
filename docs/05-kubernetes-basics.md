# 05. Основы Kubernetes

## Содержание
- [Что такое Kubernetes?](#что-такое-kubernetes)
- [Архитектура Kubernetes](#архитектура-kubernetes)
- [Основные объекты](#основные-объекты)
- [Pod](#pod)
- [Deployment](#deployment)
- [Service](#service)
- [Ingress](#ingress)
- [Namespace](#namespace)
- [kubectl: работа с кластером](#kubectl-работа-с-кластером)
- [YAML-манифесты](#yaml-манифесты)
- [Практика: деплой BFF](#практика-деплой-bff)

---

## Что такое Kubernetes?

**Kubernetes** (K8s) — это платформа для автоматизации развёртывания, масштабирования и управления контейнеризированными приложениями.

### Почему Kubernetes?

Docker Compose хорош для разработки, но в production нужно больше:

| Проблема | Docker Compose | Kubernetes |
|----------|----------------|------------|
| Сервер упал | Контейнеры остановились | Автоматический перезапуск на другом сервере |
| Высокая нагрузка | Ручное масштабирование | Автоматическое масштабирование (HPA) |
| Обновление версии | Простой во время обновления | Rolling update без простоя |
| Много серверов | Невозможно | Кластер из сотен серверов |
| Отказ части серверов | Катастрофа | Перераспределение нагрузки |

### Аналогия

Представьте **дирижёра оркестра**:
- **Музыканты** = контейнеры (выполняют работу)
- **Партитура** = YAML-манифесты (описание того, что должно играть)
- **Дирижёр** = Kubernetes (следит, чтобы всё звучало правильно)

Если музыкант ошибся (контейнер упал) — дирижёр заметит и исправит.

---

## Архитектура Kubernetes

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           KUBERNETES CLUSTER                             │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                      CONTROL PLANE (Master)                      │   │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────────┐ │   │
│  │  │ API Server   │ │   etcd       │ │ Controller Manager       │ │   │
│  │  │ (вход в K8s) │ │ (хранилище) │ │ (следит за состоянием)   │ │   │
│  │  └──────────────┘ └──────────────┘ └──────────────────────────┘ │   │
│  │  ┌──────────────────────────────────────────────────────────┐   │   │
│  │  │                    Scheduler                              │   │   │
│  │  │           (решает на каком узле запустить под)            │   │   │
│  │  └──────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    WORKER NODES (рабочие узлы)                   │   │
│  │                                                                  │   │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │   │
│  │  │   Node 1        │  │   Node 2        │  │   Node 3        │  │   │
│  │  │ ┌─────────────┐ │  │ ┌─────────────┐ │  │ ┌─────────────┐ │  │   │
│  │  │ │   kubelet   │ │  │ │   kubelet   │ │  │ │   kubelet   │ │  │   │
│  │  │ │ (агент узла)│ │  │ │             │ │  │ │             │ │  │   │
│  │  │ └─────────────┘ │  │ └─────────────┘ │  │ └─────────────┘ │  │   │
│  │  │ ┌────┐ ┌────┐   │  │ ┌────┐ ┌────┐   │  │ ┌────┐ ┌────┐   │  │   │
│  │  │ │Pod1│ │Pod2│   │  │ │Pod3│ │Pod4│   │  │ │Pod5│ │Pod6│   │  │   │
│  │  │ └────┘ └────┘   │  │ └────┘ └────┘   │  │ └────┘ └────┘   │  │   │
│  │  └─────────────────┘  └─────────────────┘  └─────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

### Компоненты Control Plane

| Компонент | Описание |
|-----------|----------|
| **API Server** | Единственная точка входа в кластер. Все команды идут через него |
| **etcd** | Распределённое хранилище ключ-значение. Хранит состояние кластера |
| **Scheduler** | Выбирает на каком узле запустить под |
| **Controller Manager** | Следит чтобы желаемое состояние соответствовало фактическому |

### Компоненты Worker Node

| Компонент | Описание |
|-----------|----------|
| **kubelet** | Агент на каждом узле. Запускает поды по указанию API Server |
| **kube-proxy** | Сетевой прокси. Обеспечивает сетевое взаимодействие |
| **Container Runtime** | Docker/containerd — запускает контейнеры |

---

## Основные объекты

### Иерархия объектов

```
Cluster
└── Namespace
    ├── Deployment ──────────► ReplicaSet ──────────► Pod ──────────► Container
    ├── Service
    ├── Ingress
    ├── ConfigMap
    ├── Secret
    └── HorizontalPodAutoscaler
```

### Связь объектов

```
┌──────────────────────────────────────────────────────────────────────┐
│                            Namespace: ml-platform                     │
│                                                                       │
│   ┌────────────┐     создаёт      ┌────────────┐     создаёт         │
│   │ Deployment │ ───────────────▶ │ ReplicaSet │ ───────────────▶    │
│   │   (bff)    │                  │            │                      │
│   └────────────┘                  └────────────┘                      │
│         │                                              ┌─────────┐    │
│         │ использует                                   │   Pod   │    │
│         ▼                                              │ ┌─────┐ │    │
│   ┌────────────┐                                       │ │ bff │ │    │
│   │ ConfigMap  │◀──────────── монтирует ───────────────│ └─────┘ │    │
│   └────────────┘                                       └────┬────┘    │
│                                                             │         │
│   ┌────────────┐                  ┌────────────┐            │         │
│   │  Service   │◀─────────────────│  Ingress   │◀───────────┘         │
│   │  (bff-svc) │   направляет     │            │   направляет         │
│   └────────────┘   трафик         └────────────┘   внешний трафик     │
│         │                                                             │
│         └──────────────▶ Pod (через selector)                        │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Pod

**Pod** — минимальная единица развёртывания в Kubernetes. Содержит один или несколько контейнеров.

### Характеристики Pod

- Контейнеры в поде делят сеть (localhost) и storage
- Pod имеет уникальный IP внутри кластера
- Pod — эфемерный (может быть пересоздан в любой момент)
- Никогда не создавайте Pod напрямую, используйте Deployment

### Манифест Pod

```yaml
# Только для примера! Не используйте Pod напрямую
apiVersion: v1
kind: Pod
metadata:
  name: bff-pod
  labels:
    app: bff
spec:
  containers:
    - name: bff
      image: ghcr.io/username/ml-platform-bff:1.0.0
      ports:
        - containerPort: 8000
      env:
        - name: DATABASE_URL
          value: "postgresql://user:pass@postgres:5432/db"
      resources:
        requests:
          memory: "128Mi"
          cpu: "100m"
        limits:
          memory: "256Mi"
          cpu: "500m"
```

### Объяснение полей

```yaml
apiVersion: v1              # Версия API Kubernetes
kind: Pod                   # Тип объекта
metadata:
  name: bff-pod             # Уникальное имя в namespace
  labels:                   # Метки для поиска и группировки
    app: bff
    environment: production
spec:
  containers:               # Список контейнеров
    - name: bff             # Имя контейнера
      image: ...            # Docker-образ
      ports:
        - containerPort: 8000  # Порт внутри контейнера
      env:                     # Переменные окружения
        - name: KEY
          value: "value"
      resources:            # Ресурсы (CPU, память)
        requests:           # Минимум (для планировщика)
          memory: "128Mi"
          cpu: "100m"       # 100 миллиядер = 0.1 CPU
        limits:             # Максимум (жёсткий лимит)
          memory: "256Mi"
          cpu: "500m"
```

---

## Deployment

**Deployment** — контроллер, который управляет ReplicaSet и обеспечивает:
- Заданное количество реплик (копий) пода
- Rolling updates (обновление без простоя)
- Rollback (откат к предыдущей версии)

### Манифест Deployment

```yaml
# k8s/base/bff-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bff
  labels:
    app: bff
spec:
  replicas: 3                    # Количество копий
  selector:                      # Как найти поды этого Deployment
    matchLabels:
      app: bff
  template:                      # Шаблон пода
    metadata:
      labels:
        app: bff                 # Должен совпадать с selector
    spec:
      containers:
        - name: bff
          image: ghcr.io/username/ml-platform-bff:1.0.0
          ports:
            - containerPort: 8000
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: bff-secrets
                  key: database-url
            - name: ENVIRONMENT
              valueFrom:
                configMapKeyRef:
                  name: bff-config
                  key: environment
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          # Проверка готовности
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 10
          # Проверка жизнеспособности
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 15
            periodSeconds: 20
  # Стратегия обновления
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1              # Максимум дополнительных подов
      maxUnavailable: 0        # Минимум доступных подов
```

### Как работает Deployment

```
                    Deployment (replicas: 3)
                           │
                           │ управляет
                           ▼
                     ReplicaSet
                           │
           ┌───────────────┼───────────────┐
           │               │               │
           ▼               ▼               ▼
        ┌─────┐         ┌─────┐         ┌─────┐
        │Pod 1│         │Pod 2│         │Pod 3│
        └─────┘         └─────┘         └─────┘
```

### Rolling Update

При обновлении версии образа:

```
Шаг 1: Создаём новый под
┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐
│v1.0 │  │v1.0 │  │v1.0 │  │v1.1 │ ← новый
└─────┘  └─────┘  └─────┘  └─────┘

Шаг 2: Когда новый готов, удаляем старый
┌─────┐  ┌─────┐  ┌─────┐
│v1.0 │  │v1.0 │  │v1.1 │
└─────┘  └─────┘  └─────┘

Шаг 3: Повторяем
┌─────┐  ┌─────┐  ┌─────┐
│v1.0 │  │v1.1 │  │v1.1 │
└─────┘  └─────┘  └─────┘

Шаг 4: Готово
┌─────┐  ┌─────┐  ┌─────┐
│v1.1 │  │v1.1 │  │v1.1 │
└─────┘  └─────┘  └─────┘
```

**Ни один момент времени сервис не был недоступен!**

---

## Service

**Service** — абстракция, которая определяет логический набор подов и политику доступа к ним.

### Зачем нужен Service?

- Поды эфемерны, их IP меняются
- Service предоставляет стабильный IP и DNS-имя
- Балансировка нагрузки между подами

### Типы Service

| Тип | Описание | Использование |
|-----|----------|---------------|
| `ClusterIP` | Доступен только внутри кластера | Внутренние сервисы |
| `NodePort` | Открывает порт на каждом узле | Тестирование |
| `LoadBalancer` | Создаёт облачный балансировщик | Production в облаке |

### Манифест Service

```yaml
# k8s/base/bff-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: bff-service
spec:
  type: ClusterIP              # Тип сервиса
  selector:                    # Какие поды обслуживать
    app: bff                   # Поды с label app=bff
  ports:
    - name: http
      port: 80                 # Порт сервиса
      targetPort: 8000         # Порт контейнера
      protocol: TCP
```

### Как работает Service

```
                     Запрос на bff-service:80
                              │
                              ▼
                    ┌──────────────────┐
                    │     Service      │
                    │   bff-service    │
                    │   ClusterIP:     │
                    │   10.96.45.123   │
                    └────────┬─────────┘
                             │
            ┌────────────────┼────────────────┐
            │ selector:      │                │
            │ app: bff       │                │
            ▼                ▼                ▼
        ┌─────────┐     ┌─────────┐     ┌─────────┐
        │  Pod 1  │     │  Pod 2  │     │  Pod 3  │
        │ app:bff │     │ app:bff │     │ app:bff │
        │ :8000   │     │ :8000   │     │ :8000   │
        └─────────┘     └─────────┘     └─────────┘
```

### DNS в Kubernetes

Service автоматически получает DNS-имя:

```
{service-name}.{namespace}.svc.cluster.local

Примеры:
bff-service.ml-platform.svc.cluster.local
postgres.ml-platform.svc.cluster.local

# Внутри того же namespace можно сокращать:
bff-service
postgres
```

---

## Ingress

**Ingress** — объект, управляющий внешним HTTP/HTTPS доступом к сервисам.

### Ingress vs Service LoadBalancer

| Ingress | Service LoadBalancer |
|---------|---------------------|
| Один IP для всех сервисов | Отдельный IP для каждого |
| HTTP/HTTPS маршрутизация | Только TCP/UDP |
| Поддержка SSL/TLS | Нужно настраивать отдельно |
| Path-based routing | Нет |
| Host-based routing | Нет |

### Манифест Ingress

```yaml
# k8s/base/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ml-platform-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - ml-platform.example.com
      secretName: ml-platform-tls
  rules:
    - host: ml-platform.example.com
      http:
        paths:
          # Frontend
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
          # BFF API
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: bff-service
                port:
                  number: 80
```

### Как работает Ingress

```
                         Интернет
                            │
                            ▼
                 ┌─────────────────────┐
                 │    Ingress Controller │
                 │       (nginx)         │
                 └──────────┬────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
   path: /            path: /api          path: /grafana
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│frontend-service│  │  bff-service  │  │grafana-service│
└───────────────┘  └───────────────┘  └───────────────┘
```

### Ingress Controller

**Важно:** Ingress — это только конфигурация. Для его работы нужен **Ingress Controller** (обычно nginx):

```bash
# Установка nginx-ingress через Helm
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx
```

---

## Namespace

**Namespace** — виртуальный кластер внутри физического. Позволяет изолировать ресурсы.

### Зачем нужен Namespace?

- Разделение окружений (dev, staging, prod)
- Разделение команд/проектов
- Лимиты ресурсов на уровне namespace
- Сетевые политики между namespaces

### Манифест Namespace

```yaml
# k8s/base/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ml-platform
  labels:
    name: ml-platform
    environment: production
```

### Стандартные namespaces

| Namespace | Описание |
|-----------|----------|
| `default` | Namespace по умолчанию |
| `kube-system` | Системные компоненты K8s |
| `kube-public` | Публичные ресурсы |
| `kube-node-lease` | Heartbeat узлов |

### Работа с namespaces

```bash
# Создание
kubectl create namespace ml-platform

# Список namespaces
kubectl get namespaces

# Установка namespace по умолчанию
kubectl config set-context --current --namespace=ml-platform

# Команды с указанием namespace
kubectl get pods -n ml-platform
kubectl get pods --all-namespaces  # Все namespaces
```

---

## kubectl: работа с кластером

**kubectl** — CLI для управления Kubernetes.

### Подключение к кластеру

```bash
# Проверка подключения
kubectl cluster-info

# Проверка версии
kubectl version

# Просмотр конфигурации
kubectl config view

# Список контекстов (кластеров)
kubectl config get-contexts

# Переключение контекста
kubectl config use-context my-cluster
```

### Основные команды

```bash
# Получить ресурсы
kubectl get pods                    # Список подов
kubectl get pods -o wide            # С дополнительной информацией
kubectl get deployments             # Список deployments
kubectl get services                # Список сервисов
kubectl get all                     # Все ресурсы

# Детальная информация
kubectl describe pod <pod-name>
kubectl describe deployment bff

# Логи
kubectl logs <pod-name>
kubectl logs -f <pod-name>          # Follow
kubectl logs <pod-name> -c <container>  # Конкретный контейнер

# Выполнение команд в контейнере
kubectl exec -it <pod-name> -- bash
kubectl exec <pod-name> -- ls /app

# Применение манифеста
kubectl apply -f deployment.yaml
kubectl apply -f k8s/               # Все файлы в директории

# Удаление
kubectl delete -f deployment.yaml
kubectl delete pod <pod-name>
kubectl delete deployment bff

# Масштабирование
kubectl scale deployment bff --replicas=5

# Обновление образа
kubectl set image deployment/bff bff=ghcr.io/user/bff:2.0.0

# Откат
kubectl rollout undo deployment/bff
kubectl rollout history deployment/bff  # История

# Проброс порта (для отладки)
kubectl port-forward pod/<pod-name> 8000:8000
kubectl port-forward svc/bff-service 8000:80
```

### Полезные флаги

```bash
-n, --namespace     # Указать namespace
-o wide             # Больше информации
-o yaml             # Вывод в YAML
-o json             # Вывод в JSON
-w, --watch         # Следить за изменениями
-l, --selector      # Фильтр по labels
```

### Примеры

```bash
# Все поды в namespace ml-platform
kubectl get pods -n ml-platform

# Поды с определённым label
kubectl get pods -l app=bff

# Следить за подами
kubectl get pods -w

# Экспорт deployment в YAML
kubectl get deployment bff -o yaml > bff-deployment.yaml

# Поиск причины ошибки
kubectl describe pod <failing-pod>
kubectl logs <failing-pod> --previous  # Логи предыдущего контейнера
```

---

## YAML-манифесты

### Структура манифеста

```yaml
apiVersion: <версия API>      # v1, apps/v1, networking.k8s.io/v1
kind: <тип ресурса>           # Pod, Deployment, Service...
metadata:
  name: <имя>                 # Уникальное в namespace
  namespace: <namespace>      # По умолчанию: default
  labels:                     # Произвольные метки
    key: value
  annotations:                # Произвольные аннотации
    key: value
spec:                         # Желаемое состояние
  ...                         # Зависит от kind
```

### apiVersion для разных объектов

| Объект | apiVersion |
|--------|------------|
| Pod | `v1` |
| Service | `v1` |
| ConfigMap | `v1` |
| Secret | `v1` |
| Namespace | `v1` |
| Deployment | `apps/v1` |
| ReplicaSet | `apps/v1` |
| StatefulSet | `apps/v1` |
| Ingress | `networking.k8s.io/v1` |
| HPA | `autoscaling/v2` |

### Несколько объектов в одном файле

```yaml
# k8s/bff.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bff
spec:
  # ...
---                           # Разделитель документов YAML
apiVersion: v1
kind: Service
metadata:
  name: bff-service
spec:
  # ...
```

---

## Практика: деплой BFF

Создадим полный набор манифестов для BFF сервиса:

### 1. Namespace

```yaml
# k8s/base/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ml-platform
```

### 2. ConfigMap

```yaml
# k8s/base/bff-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: bff-config
  namespace: ml-platform
data:
  ENVIRONMENT: "production"
  LOG_LEVEL: "INFO"
  KAFKA_TOPIC: "training-tasks"
```

### 3. Secret (только пример, в реальности используем Vault)

```yaml
# k8s/base/bff-secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: bff-secrets
  namespace: ml-platform
type: Opaque
stringData:                    # stringData автоматически кодирует в base64
  database-url: "postgresql://user:password@postgres:5432/mlplatform"
  jwt-secret: "super-secret-key"
```

### 4. Deployment

```yaml
# k8s/base/bff-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bff
  namespace: ml-platform
  labels:
    app: bff
spec:
  replicas: 2
  selector:
    matchLabels:
      app: bff
  template:
    metadata:
      labels:
        app: bff
    spec:
      containers:
        - name: bff
          image: ghcr.io/username/ml-platform-bff:1.0.0
          ports:
            - containerPort: 8000
          envFrom:
            - configMapRef:
                name: bff-config
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: bff-secrets
                  key: database-url
            - name: JWT_SECRET_KEY
              valueFrom:
                secretKeyRef:
                  name: bff-secrets
                  key: jwt-secret
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 15
            periodSeconds: 20
```

### 5. Service

```yaml
# k8s/base/bff-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: bff-service
  namespace: ml-platform
spec:
  type: ClusterIP
  selector:
    app: bff
  ports:
    - name: http
      port: 80
      targetPort: 8000
```

### 6. Применение

```bash
# Применить все манифесты
kubectl apply -f k8s/base/

# Или по одному
kubectl apply -f k8s/base/namespace.yaml
kubectl apply -f k8s/base/bff-configmap.yaml
kubectl apply -f k8s/base/bff-secret.yaml
kubectl apply -f k8s/base/bff-deployment.yaml
kubectl apply -f k8s/base/bff-service.yaml

# Проверка
kubectl get all -n ml-platform
```

---

## Следующие шаги

Теперь вы знаете основы Kubernetes. В следующем разделе научимся упаковывать манифесты в Helm-чарты для удобного управления:

➡️ [06. Helm Charts](./06-helm-charts.md)

---

## Чеклист

- [ ] Понимаю архитектуру Kubernetes (Control Plane, Worker Nodes)
- [ ] Знаю основные объекты: Pod, Deployment, Service, Ingress
- [ ] Умею работать с kubectl
- [ ] Понимаю структуру YAML-манифестов
- [ ] Создал namespace для проекта
- [ ] Создал Deployment и Service для BFF
- [ ] Понимаю как работает Service discovery (DNS)
- [ ] Понимаю разницу между ClusterIP и LoadBalancer

