# 07. Kubernetes Configs: ConfigMaps, HPA, Probes, Resources

## Содержание
- [ConfigMap](#configmap)
- [Secrets](#secrets)
- [Resource Limits](#resource-limits)
- [Probes](#probes)
- [Horizontal Pod Autoscaler (HPA)](#horizontal-pod-autoscaler-hpa)
- [Pod Disruption Budget](#pod-disruption-budget)
- [Network Policies](#network-policies)
- [Практика](#практика)

---

## ConfigMap

**ConfigMap** — объект для хранения конфигурационных данных в виде пар ключ-значение. Используется для отделения конфигурации от кода.

### Зачем нужен ConfigMap?

- Отделение конфигурации от образа
- Разные настройки для разных окружений
- Изменение конфигурации без пересборки образа
- Хранение конфигурационных файлов

### Создание ConfigMap

#### Способ 1: YAML манифест

```yaml
# k8s/base/bff-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: bff-config
  namespace: ml-platform
data:
  # Простые значения
  ENVIRONMENT: "production"
  LOG_LEVEL: "INFO"
  KAFKA_TOPIC: "training-tasks"
  KAFKA_BOOTSTRAP_SERVERS: "kafka:9092"
  
  # Многострочные значения (файлы конфигурации)
  config.json: |
    {
      "app_name": "BFF Service",
      "version": "1.0.0",
      "features": {
        "enable_cache": true,
        "cache_ttl": 300
      }
    }
  
  nginx.conf: |
    server {
        listen 80;
        location / {
            proxy_pass http://localhost:8000;
        }
    }
```

#### Способ 2: Из файла

```bash
# Из одного файла
kubectl create configmap app-config --from-file=config.json

# Из директории (каждый файл = ключ)
kubectl create configmap app-config --from-file=./configs/

# Из env файла
kubectl create configmap app-config --from-env-file=.env

# Из литералов
kubectl create configmap app-config \
  --from-literal=ENVIRONMENT=production \
  --from-literal=LOG_LEVEL=INFO
```

### Использование ConfigMap

#### Как переменные окружения

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bff
spec:
  template:
    spec:
      containers:
        - name: bff
          # Способ 1: Все ключи как переменные
          envFrom:
            - configMapRef:
                name: bff-config
          
          # Способ 2: Конкретные ключи
          env:
            - name: APP_ENVIRONMENT
              valueFrom:
                configMapKeyRef:
                  name: bff-config
                  key: ENVIRONMENT
```

#### Как файлы (volume mount)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bff
spec:
  template:
    spec:
      containers:
        - name: bff
          volumeMounts:
            - name: config-volume
              mountPath: /app/config
              readOnly: true
            # Или конкретный файл
            - name: nginx-config
              mountPath: /etc/nginx/nginx.conf
              subPath: nginx.conf
      volumes:
        - name: config-volume
          configMap:
            name: bff-config
        - name: nginx-config
          configMap:
            name: bff-config
            items:
              - key: nginx.conf
                path: nginx.conf
```

### Автоматическое обновление подов

ConfigMap изменения **не перезапускают** поды автоматически. Решения:

```yaml
# Способ 1: Аннотация с checksum (в Helm)
template:
  metadata:
    annotations:
      checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}

# Способ 2: Reloader (отдельный контроллер)
# https://github.com/stakater/Reloader
metadata:
  annotations:
    reloader.stakater.com/auto: "true"
```

---

## Secrets

**Secret** — объект для хранения чувствительных данных (пароли, токены, ключи). Данные хранятся в base64.

### Важно: Secrets не шифруются!

По умолчанию Secrets хранятся в etcd в base64 (не шифрование!). Для production используйте:
- **HashiCorp Vault** (рассмотрим позже)
- **Sealed Secrets**
- **External Secrets Operator**
- **Encryption at rest** в etcd

### Создание Secret

```yaml
# k8s/base/bff-secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: bff-secrets
  namespace: ml-platform
type: Opaque
# stringData автоматически кодирует в base64
stringData:
  DATABASE_URL: "postgresql://user:password@postgres:5432/db"
  JWT_SECRET_KEY: "super-secret-key"

# Или уже закодированные данные
data:
  API_KEY: c3VwZXItc2VjcmV0LWFwaS1rZXk=  # base64
```

### Типы Secrets

| Тип | Описание |
|-----|----------|
| `Opaque` | Произвольные данные (по умолчанию) |
| `kubernetes.io/tls` | TLS сертификаты |
| `kubernetes.io/dockerconfigjson` | Docker registry credentials |
| `kubernetes.io/basic-auth` | Basic authentication |
| `kubernetes.io/ssh-auth` | SSH credentials |

### Использование Secret

```yaml
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      containers:
        - name: bff
          # Все секреты как переменные
          envFrom:
            - secretRef:
                name: bff-secrets
          
          # Конкретные ключи
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: bff-secrets
                  key: DATABASE_URL
          
          # Как файлы
          volumeMounts:
            - name: secrets
              mountPath: /app/secrets
              readOnly: true
      volumes:
        - name: secrets
          secret:
            secretName: bff-secrets
```

### Создание из командной строки

```bash
# Из литералов
kubectl create secret generic bff-secrets \
  --from-literal=DATABASE_URL='postgresql://user:pass@host/db' \
  --from-literal=JWT_SECRET='secret'

# Из файла
kubectl create secret generic tls-certs \
  --from-file=tls.crt=./certs/server.crt \
  --from-file=tls.key=./certs/server.key

# TLS секрет
kubectl create secret tls my-tls-secret \
  --cert=./certs/server.crt \
  --key=./certs/server.key

# Docker registry
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=username \
  --docker-password=token
```

---

## Resource Limits

Kubernetes позволяет ограничивать ресурсы (CPU, память) для контейнеров.

### Requests vs Limits

| Параметр | Описание |
|----------|----------|
| **requests** | Гарантированные ресурсы. Используются планировщиком |
| **limits** | Максимальные ресурсы. При превышении — OOMKill или throttling |

### Единицы измерения

**CPU:**
- `1` = 1 ядро CPU
- `500m` = 500 миллиядер = 0.5 CPU
- `100m` = 0.1 CPU

**Память:**
- `128Mi` = 128 мебибайт
- `1Gi` = 1 гибибайт
- `256M` = 256 мегабайт (десятичная)

### Пример

```yaml
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      containers:
        - name: bff
          resources:
            requests:
              cpu: "100m"       # Минимум 0.1 CPU
              memory: "128Mi"   # Минимум 128 MiB
            limits:
              cpu: "500m"       # Максимум 0.5 CPU
              memory: "512Mi"   # Максимум 512 MiB
```

### Что происходит при превышении?

```
┌─────────────────────────────────────────────────────────────────┐
│                     Превышение лимитов                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  CPU превышен:                                                  │
│  ┌─────────────────────────────────────────────────────┐       │
│  │ Контейнер получает throttling (замедление)          │       │
│  │ Приложение работает медленнее, но НЕ убивается      │       │
│  └─────────────────────────────────────────────────────┘       │
│                                                                 │
│  Memory превышен:                                               │
│  ┌─────────────────────────────────────────────────────┐       │
│  │ Контейнер убивается (OOMKilled)                     │       │
│  │ Pod перезапускается                                  │       │
│  │ CrashLoopBackOff при постоянных перезапусках        │       │
│  └─────────────────────────────────────────────────────┘       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Рекомендации по ресурсам

| Сервис | requests CPU | limits CPU | requests Mem | limits Mem |
|--------|-------------|-----------|--------------|------------|
| Frontend (nginx) | 50m | 200m | 64Mi | 128Mi |
| BFF (FastAPI) | 100m | 500m | 128Mi | 512Mi |
| Train Worker (ML) | 500m | 2000m | 1Gi | 4Gi |
| Artifact Service | 100m | 500m | 128Mi | 256Mi |

### LimitRange — ограничения на уровне namespace

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: ml-platform
spec:
  limits:
    # Значения по умолчанию для контейнеров
    - type: Container
      default:
        cpu: "500m"
        memory: "256Mi"
      defaultRequest:
        cpu: "100m"
        memory: "128Mi"
      max:
        cpu: "4"
        memory: "8Gi"
      min:
        cpu: "50m"
        memory: "64Mi"
```

### ResourceQuota — квоты на уровне namespace

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: ml-platform-quota
  namespace: ml-platform
spec:
  hard:
    requests.cpu: "10"        # Суммарно 10 CPU requests
    requests.memory: "20Gi"   # Суммарно 20 Gi memory requests
    limits.cpu: "20"          # Суммарно 20 CPU limits
    limits.memory: "40Gi"     # Суммарно 40 Gi memory limits
    pods: "50"                # Максимум 50 подов
    services: "20"            # Максимум 20 сервисов
```

---

## Probes

**Probes** — проверки здоровья контейнера. Kubernetes использует их для:
- Определения готовности принимать трафик
- Перезапуска зависших контейнеров

### Типы Probes

| Probe | Назначение |
|-------|------------|
| **livenessProbe** | Контейнер жив? Если нет — перезапустить |
| **readinessProbe** | Контейнер готов принимать трафик? Если нет — убрать из Service |
| **startupProbe** | Контейнер запустился? Для медленно стартующих приложений |

### Методы проверки

```yaml
# HTTP GET запрос
httpGet:
  path: /health
  port: 8000
  httpHeaders:
    - name: Custom-Header
      value: "value"

# TCP соединение
tcpSocket:
  port: 8000

# Выполнение команды
exec:
  command:
    - cat
    - /tmp/healthy

# gRPC (Kubernetes 1.24+)
grpc:
  port: 50051
```

### Полный пример

```yaml
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      containers:
        - name: bff
          ports:
            - containerPort: 8000
          
          # Проверка жизнеспособности
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 15   # Ждать перед первой проверкой
            periodSeconds: 20         # Интервал между проверками
            timeoutSeconds: 5         # Таймаут проверки
            failureThreshold: 3       # Сколько неудач до перезапуска
            successThreshold: 1       # Сколько успехов для "healthy"
          
          # Проверка готовности
          readinessProbe:
            httpGet:
              path: /ready
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3
            successThreshold: 1
          
          # Проверка запуска (для долго стартующих)
          startupProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 0
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 30      # 30 * 10 = 5 минут на старт
            successThreshold: 1
```

### Диаграмма работы Probes

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Жизненный цикл пода                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Создание пода                                                      │
│       │                                                             │
│       ▼                                                             │
│  ┌─────────────────┐                                                │
│  │  startupProbe   │ ← Проверка что приложение запустилось          │
│  │  (если есть)    │                                                │
│  └────────┬────────┘                                                │
│           │ успех                                                   │
│           ▼                                                         │
│  ┌─────────────────┐     ┌─────────────────┐                       │
│  │  livenessProbe  │     │ readinessProbe  │                       │
│  │                 │     │                 │                       │
│  │ Провал →        │     │ Провал →        │                       │
│  │ перезапуск      │     │ убрать из       │                       │
│  │ контейнера      │     │ Service         │                       │
│  └─────────────────┘     └─────────────────┘                       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Endpoint /health в FastAPI

```python
# app/api/health.py
from fastapi import APIRouter, Response
import asyncpg

router = APIRouter()

@router.get("/health")
async def health():
    """Liveness probe - приложение работает"""
    return {"status": "healthy"}

@router.get("/ready")
async def ready(response: Response):
    """Readiness probe - готов принимать трафик"""
    try:
        # Проверяем зависимости
        await check_database()
        await check_kafka()
        return {"status": "ready"}
    except Exception as e:
        response.status_code = 503
        return {"status": "not ready", "error": str(e)}

async def check_database():
    # Проверка подключения к БД
    pass

async def check_kafka():
    # Проверка подключения к Kafka
    pass
```

---

## Horizontal Pod Autoscaler (HPA)

**HPA** автоматически масштабирует количество подов на основе метрик (CPU, память, custom metrics).

### Как работает HPA

```
┌─────────────────────────────────────────────────────────────────────┐
│                              HPA                                     │
│                                                                     │
│  1. Собирает метрики (каждые 15 секунд)                            │
│                      │                                              │
│                      ▼                                              │
│  2. Вычисляет желаемое количество реплик:                          │
│     desiredReplicas = ceil(currentReplicas * (current / target))   │
│                      │                                              │
│                      ▼                                              │
│  3. Масштабирует Deployment                                        │
│                                                                     │
│  Пример:                                                           │
│  - Текущие реплики: 3                                              │
│  - Текущее использование CPU: 80%                                  │
│  - Целевое: 50%                                                    │
│  - Желаемое: ceil(3 * 80/50) = ceil(4.8) = 5 реплик               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Манифест HPA

```yaml
# k8s/base/train-worker-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: train-worker-hpa
  namespace: ml-platform
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: train-worker
  
  minReplicas: 2
  maxReplicas: 20
  
  metrics:
    # По CPU
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    
    # По памяти
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
    
    # По кастомной метрике (требует Prometheus Adapter)
    # - type: Pods
    #   pods:
    #     metric:
    #       name: kafka_consumer_lag
    #     target:
    #       type: AverageValue
    #       averageValue: "100"
  
  # Поведение масштабирования
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300  # 5 минут стабилизации перед scale down
      policies:
        - type: Percent
          value: 10                    # Уменьшать не более чем на 10%
          periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0    # Немедленное масштабирование вверх
      policies:
        - type: Percent
          value: 100                   # Можно удваивать
          periodSeconds: 15
        - type: Pods
          value: 4                     # Или добавлять по 4 пода
          periodSeconds: 15
      selectPolicy: Max                # Выбирать максимальное
```

### Требования для HPA

1. **Metrics Server** должен быть установлен в кластере:

```bash
# Проверка
kubectl top nodes
kubectl top pods

# Установка (если не установлен)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

2. **Resources requests** должны быть указаны в Deployment:

```yaml
resources:
  requests:
    cpu: 100m      # HPA использует это для расчёта
    memory: 128Mi
```

### Мониторинг HPA

```bash
# Статус HPA
kubectl get hpa -n ml-platform

# Детальная информация
kubectl describe hpa train-worker-hpa -n ml-platform

# Наблюдение
kubectl get hpa -n ml-platform -w
```

---

## Pod Disruption Budget

**PDB** (Pod Disruption Budget) гарантирует минимальное количество доступных подов во время обслуживания (обновления узлов, деплой).

### Зачем нужен PDB?

Без PDB при обновлении узла могут быть одновременно остановлены все поды сервиса, что приведёт к простою.

```yaml
# k8s/base/bff-pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: bff-pdb
  namespace: ml-platform
spec:
  # Минимум доступных подов
  minAvailable: 2
  
  # ИЛИ максимум недоступных
  # maxUnavailable: 1
  
  selector:
    matchLabels:
      app: bff
```

### Пример работы PDB

```
Без PDB:
Node drain → Все 3 пода убиты одновременно → ПРОСТОЙ

С PDB (minAvailable: 2):
Node drain → 1 под убит → ждём пока новый под Ready → следующий под убит → ...
                         ↳ В любой момент минимум 2 пода работают
```

---

## Network Policies

**Network Policy** — файрвол на уровне подов. По умолчанию все поды могут общаться друг с другом.

### Deny All (по умолчанию запретить)

```yaml
# k8s/base/default-deny.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: ml-platform
spec:
  podSelector: {}        # Применяется ко всем подам
  policyTypes:
    - Ingress
    - Egress
```

### Разрешить конкретный трафик

```yaml
# k8s/base/bff-network-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: bff-network-policy
  namespace: ml-platform
spec:
  podSelector:
    matchLabels:
      app: bff
  policyTypes:
    - Ingress
    - Egress
  
  # Входящий трафик
  ingress:
    # От frontend
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8000
    # От ingress controller
    - from:
        - namespaceSelector:
            matchLabels:
              name: ingress-nginx
      ports:
        - protocol: TCP
          port: 8000
  
  # Исходящий трафик
  egress:
    # К PostgreSQL
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports:
        - protocol: TCP
          port: 5432
    # К Kafka
    - to:
        - podSelector:
            matchLabels:
              app: kafka
      ports:
        - protocol: TCP
          port: 9092
    # К artifact-service
    - to:
        - podSelector:
            matchLabels:
              app: artifact-service
      ports:
        - protocol: TCP
          port: 8001
    # DNS
    - to:
        - namespaceSelector: {}
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
```

### Диаграмма Network Policy

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Network Policies                             │
│                                                                     │
│  ┌───────────┐                           ┌───────────┐              │
│  │  Frontend │──────── разрешено ───────▶│    BFF    │              │
│  └───────────┘           :8000           └─────┬─────┘              │
│                                                │                     │
│        ┌───────────────────────────────────────┼───────────────┐    │
│        │                                       │               │    │
│        ▼                                       ▼               ▼    │
│  ┌───────────┐                          ┌───────────┐   ┌─────────┐│
│  │  Postgres │                          │   Kafka   │   │Artifact ││
│  │   :5432   │                          │   :9092   │   │ :8001   ││
│  └───────────┘                          └─────┬─────┘   └─────────┘│
│                                               │                     │
│                                               ▼                     │
│                                        ┌───────────┐               │
│                                        │  Worker   │               │
│                                        └───────────┘               │
│                                                                     │
│  ✗ Прямое соединение Frontend → Kafka запрещено                   │
│  ✗ Прямое соединение Worker → BFF запрещено                       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Практика

### Полный манифест для BFF с ConfigMap, Secrets, HPA, Probes

```yaml
# k8s/bff/deployment.yaml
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
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8000"
        prometheus.io/path: "/metrics"
    spec:
      serviceAccountName: bff
      containers:
        - name: bff
          image: ghcr.io/username/ml-platform-bff:1.0.0
          ports:
            - name: http
              containerPort: 8000
          
          # ConfigMap как переменные
          envFrom:
            - configMapRef:
                name: bff-config
          
          # Секреты как переменные
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: bff-secrets
                  key: DATABASE_URL
            - name: JWT_SECRET_KEY
              valueFrom:
                secretKeyRef:
                  name: bff-secrets
                  key: JWT_SECRET_KEY
          
          # Ресурсы
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
          
          # Probes
          livenessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 15
            periodSeconds: 20
            timeoutSeconds: 5
            failureThreshold: 3
          
          readinessProbe:
            httpGet:
              path: /ready
              port: http
            initialDelaySeconds: 5
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3
          
          startupProbe:
            httpGet:
              path: /health
              port: http
            periodSeconds: 10
            failureThreshold: 30
          
          # Security context
          securityContext:
            runAsNonRoot: true
            runAsUser: 1000
            readOnlyRootFilesystem: true
            allowPrivilegeEscalation: false
          
          # Volumes
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      
      volumes:
        - name: tmp
          emptyDir: {}
      
      # Распределение по узлам
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: bff
                topologyKey: kubernetes.io/hostname
---
# Service
apiVersion: v1
kind: Service
metadata:
  name: bff
  namespace: ml-platform
spec:
  type: ClusterIP
  selector:
    app: bff
  ports:
    - name: http
      port: 80
      targetPort: http
---
# HPA
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: bff
  namespace: ml-platform
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: bff
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
---
# PDB
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: bff
  namespace: ml-platform
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: bff
```

---

## Следующие шаги

Теперь у вас есть полные знания о конфигурации Kubernetes. В следующем разделе настроим CI/CD:

➡️ [08. GitHub Actions CI/CD](./08-github-actions-cicd.md)

---

## Чеклист

- [ ] Созданы ConfigMaps для всех сервисов
- [ ] Созданы Secrets (временно, позже заменим на Vault)
- [ ] Настроены resource requests и limits
- [ ] Настроены liveness и readiness probes
- [ ] Настроен HPA для Train Worker
- [ ] Настроены PDB для критичных сервисов
- [ ] Настроены Network Policies
- [ ] Понимаю разницу между requests и limits
- [ ] Понимаю как работает HPA

