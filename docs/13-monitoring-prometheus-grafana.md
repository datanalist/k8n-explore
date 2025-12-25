# 13. Мониторинг: Prometheus + Grafana

## Содержание
- [Обзор мониторинга](#обзор-мониторинга)
- [Prometheus](#prometheus)
- [Grafana](#grafana)
- [Метрики приложения](#метрики-приложения)
- [Дашборды](#дашборды)
- [Алерты](#алерты)
- [Логирование](#логирование)

---

## Обзор мониторинга

### Зачем нужен мониторинг?

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Без мониторинга                                  │
│                                                                     │
│  "Сайт не работает!" ◀── Пользователь                              │
│         │                                                           │
│         ▼                                                           │
│  "Что случилось?" ◀── Разработчик                                  │
│         │                                                           │
│         ▼                                                           │
│  🔍 Поиск проблемы в логах (часы)                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                    С мониторингом                                   │
│                                                                     │
│  📊 Prometheus: CPU 95%, Memory 90%                                │
│         │                                                           │
│         ▼                                                           │
│  🔔 Alert: "BFF высокая нагрузка"                                  │
│         │                                                           │
│         ▼                                                           │
│  📱 Уведомление в Slack → Разработчик                              │
│         │                                                           │
│         ▼                                                           │
│  ✅ Проблема решена до того, как пользователь заметил              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Архитектура мониторинга

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Monitoring Stack                                  │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                      Applications                            │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        │   │
│  │  │Frontend │  │   BFF   │  │ Worker  │  │ Artifact│        │   │
│  │  │ /metrics│  │ /metrics│  │ /metrics│  │ /metrics│        │   │
│  │  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘        │   │
│  └───────┼────────────┼────────────┼────────────┼──────────────┘   │
│          │            │            │            │                   │
│          └────────────┴─────┬──────┴────────────┘                   │
│                             │ scrape                                │
│                             ▼                                       │
│                    ┌─────────────────┐                             │
│                    │   Prometheus    │                             │
│                    │   (сбор метрик) │                             │
│                    └────────┬────────┘                             │
│                             │ query                                 │
│                             ▼                                       │
│                    ┌─────────────────┐      ┌─────────────────┐    │
│                    │    Grafana      │      │  AlertManager   │    │
│                    │  (визуализация) │      │  (уведомления)  │    │
│                    └─────────────────┘      └─────────────────┘    │
│                             │                       │               │
│                             ▼                       ▼               │
│                    ┌─────────────────┐      ┌─────────────────┐    │
│                    │   Дашборды      │      │ Slack/PagerDuty │    │
│                    └─────────────────┘      └─────────────────┘    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Prometheus

### Установка через Helm

```bash
# Prometheus Operator (включает Prometheus, Grafana, AlertManager)
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false
```

### Кастомные values

```yaml
# helm/prometheus-values.yaml
prometheus:
  prometheusSpec:
    retention: 15d
    resources:
      requests:
        cpu: 200m
        memory: 512Mi
      limits:
        cpu: 1000m
        memory: 2Gi
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: standard
          resources:
            requests:
              storage: 50Gi
    # Собирать метрики со всех ServiceMonitor
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false

grafana:
  enabled: true
  adminPassword: admin  # Изменить в production!
  persistence:
    enabled: true
    size: 10Gi
  
  # Дашборды по умолчанию
  defaultDashboardsEnabled: true
  
  # Data sources
  datasources:
    datasources.yaml:
      apiVersion: 1
      datasources:
        - name: Prometheus
          type: prometheus
          url: http://prometheus-kube-prometheus-prometheus:9090
          isDefault: true

alertmanager:
  enabled: true
  config:
    route:
      receiver: 'slack'
      routes:
        - match:
            severity: critical
          receiver: 'pagerduty'
    receivers:
      - name: 'slack'
        slack_configs:
          - api_url: 'https://hooks.slack.com/services/xxx'
            channel: '#alerts'
      - name: 'pagerduty'
        pagerduty_configs:
          - service_key: '<key>'
```

### ServiceMonitor для приложений

```yaml
# k8s/monitoring/bff-servicemonitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: bff
  namespace: ml-platform
  labels:
    app: bff
spec:
  selector:
    matchLabels:
      app: bff
  endpoints:
    - port: http
      path: /metrics
      interval: 15s
  namespaceSelector:
    matchNames:
      - ml-platform
```

---

## Grafana

### Доступ к Grafana

```bash
# Port forward
kubectl port-forward svc/prometheus-grafana -n monitoring 3000:80

# Открыть http://localhost:3000
# Логин: admin
# Пароль: (из secrets или указанный в values)
```

### Получение пароля

```bash
kubectl get secret prometheus-grafana -n monitoring \
  -o jsonpath="{.data.admin-password}" | base64 -d
```

### Настройка Ingress

```yaml
# k8s/monitoring/grafana-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: grafana
  namespace: monitoring
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - grafana.example.com
      secretName: grafana-tls
  rules:
    - host: grafana.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: prometheus-grafana
                port:
                  number: 80
```

---

## Метрики приложения

### FastAPI + Prometheus

```python
# app/core/metrics.py
from prometheus_client import Counter, Histogram, Gauge, generate_latest, CONTENT_TYPE_LATEST
from fastapi import Request, Response
from starlette.middleware.base import BaseHTTPMiddleware
import time

# Метрики
REQUEST_COUNT = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'endpoint', 'status']
)

REQUEST_LATENCY = Histogram(
    'http_request_duration_seconds',
    'HTTP request latency',
    ['method', 'endpoint'],
    buckets=[0.01, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0]
)

ACTIVE_REQUESTS = Gauge(
    'http_requests_active',
    'Active HTTP requests'
)

# Бизнес-метрики
EXPERIMENTS_CREATED = Counter(
    'experiments_created_total',
    'Total experiments created',
    ['model_type']
)

EXPERIMENTS_COMPLETED = Counter(
    'experiments_completed_total',
    'Total experiments completed',
    ['model_type', 'status']
)

TRAINING_DURATION = Histogram(
    'training_duration_seconds',
    'Training duration',
    ['model_type'],
    buckets=[60, 120, 300, 600, 1200, 1800, 3600]
)


class PrometheusMiddleware(BaseHTTPMiddleware):
    """Middleware для сбора метрик"""
    
    async def dispatch(self, request: Request, call_next):
        method = request.method
        endpoint = request.url.path
        
        ACTIVE_REQUESTS.inc()
        start_time = time.time()
        
        try:
            response = await call_next(request)
            status = response.status_code
        except Exception as e:
            status = 500
            raise
        finally:
            duration = time.time() - start_time
            ACTIVE_REQUESTS.dec()
            
            REQUEST_COUNT.labels(
                method=method,
                endpoint=endpoint,
                status=status
            ).inc()
            
            REQUEST_LATENCY.labels(
                method=method,
                endpoint=endpoint
            ).observe(duration)
        
        return response
```

### Endpoint /metrics

```python
# app/api/metrics.py
from fastapi import APIRouter, Response
from prometheus_client import generate_latest, CONTENT_TYPE_LATEST

router = APIRouter()


@router.get("/metrics")
async def metrics():
    """Prometheus metrics endpoint"""
    return Response(
        content=generate_latest(),
        media_type=CONTENT_TYPE_LATEST
    )
```

### Регистрация middleware

```python
# app/main.py
from fastapi import FastAPI
from app.core.metrics import PrometheusMiddleware
from app.api import metrics

app = FastAPI()

# Middleware для метрик
app.add_middleware(PrometheusMiddleware)

# Роутер метрик
app.include_router(metrics.router)
```

### Метрики в Train Worker

```python
# app/training/trainer.py
from app.core.metrics import EXPERIMENTS_COMPLETED, TRAINING_DURATION
import time


class ModelTrainer:
    def train(self, task):
        start_time = time.time()
        status = "success"
        
        try:
            # Обучение модели
            model = self._train_model(task)
            return model
            
        except Exception as e:
            status = "failed"
            raise
            
        finally:
            duration = time.time() - start_time
            
            EXPERIMENTS_COMPLETED.labels(
                model_type=task.model_type,
                status=status
            ).inc()
            
            TRAINING_DURATION.labels(
                model_type=task.model_type
            ).observe(duration)
```

---

## Дашборды

### ML Platform Overview Dashboard

```json
{
  "title": "ML Platform Overview",
  "panels": [
    {
      "title": "Request Rate",
      "type": "graph",
      "gridPos": {"x": 0, "y": 0, "w": 12, "h": 8},
      "targets": [
        {
          "expr": "sum(rate(http_requests_total{namespace=\"ml-platform\"}[5m])) by (service)",
          "legendFormat": "{{service}}"
        }
      ]
    },
    {
      "title": "Response Time (P99)",
      "type": "graph",
      "gridPos": {"x": 12, "y": 0, "w": 12, "h": 8},
      "targets": [
        {
          "expr": "histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket{namespace=\"ml-platform\"}[5m])) by (le, service))",
          "legendFormat": "{{service}}"
        }
      ]
    },
    {
      "title": "Experiments Created",
      "type": "stat",
      "gridPos": {"x": 0, "y": 8, "w": 6, "h": 4},
      "targets": [
        {
          "expr": "sum(increase(experiments_created_total[24h]))"
        }
      ]
    },
    {
      "title": "Training Success Rate",
      "type": "gauge",
      "gridPos": {"x": 6, "y": 8, "w": 6, "h": 4},
      "targets": [
        {
          "expr": "sum(experiments_completed_total{status=\"success\"}) / sum(experiments_completed_total) * 100"
        }
      ]
    },
    {
      "title": "Average Training Duration",
      "type": "stat",
      "gridPos": {"x": 12, "y": 8, "w": 6, "h": 4},
      "targets": [
        {
          "expr": "avg(training_duration_seconds)"
        }
      ]
    },
    {
      "title": "Active Workers",
      "type": "stat",
      "gridPos": {"x": 18, "y": 8, "w": 6, "h": 4},
      "targets": [
        {
          "expr": "count(up{job=\"train-worker\"} == 1)"
        }
      ]
    },
    {
      "title": "Kafka Consumer Lag",
      "type": "graph",
      "gridPos": {"x": 0, "y": 12, "w": 12, "h": 8},
      "targets": [
        {
          "expr": "sum(kafka_consumergroup_lag{topic=\"training-tasks\"}) by (consumergroup)"
        }
      ]
    },
    {
      "title": "Pod CPU Usage",
      "type": "graph",
      "gridPos": {"x": 12, "y": 12, "w": 12, "h": 8},
      "targets": [
        {
          "expr": "sum(rate(container_cpu_usage_seconds_total{namespace=\"ml-platform\"}[5m])) by (pod)",
          "legendFormat": "{{pod}}"
        }
      ]
    }
  ]
}
```

### ConfigMap с дашбордами

```yaml
# k8s/monitoring/dashboards-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: ml-platform-dashboards
  namespace: monitoring
  labels:
    grafana_dashboard: "1"
data:
  ml-platform.json: |
    {
      "title": "ML Platform",
      ...
    }
```

---

## Алерты

### PrometheusRule

```yaml
# k8s/monitoring/alerts.yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: ml-platform-alerts
  namespace: ml-platform
  labels:
    release: prometheus
spec:
  groups:
    - name: ml-platform
      rules:
        # Высокая задержка
        - alert: HighLatency
          expr: |
            histogram_quantile(0.99, 
              sum(rate(http_request_duration_seconds_bucket{namespace="ml-platform"}[5m])) by (le, service)
            ) > 2
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High latency on {{ $labels.service }}"
            description: "P99 latency is {{ $value }}s"
        
        # Высокий error rate
        - alert: HighErrorRate
          expr: |
            sum(rate(http_requests_total{namespace="ml-platform",status=~"5.."}[5m])) 
            / sum(rate(http_requests_total{namespace="ml-platform"}[5m])) 
            > 0.05
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "High error rate in ML Platform"
            description: "Error rate is {{ $value | humanizePercentage }}"
        
        # Pod не работает
        - alert: PodDown
          expr: |
            up{namespace="ml-platform"} == 0
          for: 1m
          labels:
            severity: critical
          annotations:
            summary: "Pod {{ $labels.pod }} is down"
        
        # Высокий consumer lag
        - alert: KafkaConsumerLag
          expr: |
            sum(kafka_consumergroup_lag{topic="training-tasks"}) > 100
          for: 10m
          labels:
            severity: warning
          annotations:
            summary: "High Kafka consumer lag"
            description: "Consumer lag is {{ $value }}"
        
        # Мало свободной памяти
        - alert: HighMemoryUsage
          expr: |
            container_memory_usage_bytes{namespace="ml-platform"} 
            / container_spec_memory_limit_bytes{namespace="ml-platform"} 
            > 0.9
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High memory usage on {{ $labels.pod }}"
            description: "Memory usage is {{ $value | humanizePercentage }}"
        
        # Высокая утилизация CPU
        - alert: HighCPUUsage
          expr: |
            sum(rate(container_cpu_usage_seconds_total{namespace="ml-platform"}[5m])) by (pod)
            / sum(container_spec_cpu_quota{namespace="ml-platform"}/container_spec_cpu_period{namespace="ml-platform"}) by (pod)
            > 0.9
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High CPU usage on {{ $labels.pod }}"
        
        # Долгое обучение
        - alert: LongTrainingDuration
          expr: |
            histogram_quantile(0.95, sum(rate(training_duration_seconds_bucket[1h])) by (le)) > 3600
          for: 15m
          labels:
            severity: warning
          annotations:
            summary: "Training is taking too long"
            description: "P95 training duration is {{ $value | humanizeDuration }}"
```

### AlertManager конфигурация

```yaml
# alertmanager-config.yaml
global:
  resolve_timeout: 5m
  slack_api_url: 'https://hooks.slack.com/services/xxx'

route:
  group_by: ['alertname', 'severity']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h
  receiver: 'slack-notifications'
  routes:
    - match:
        severity: critical
      receiver: 'pagerduty-critical'

receivers:
  - name: 'slack-notifications'
    slack_configs:
      - channel: '#ml-platform-alerts'
        send_resolved: true
        title: '{{ template "slack.default.title" . }}'
        text: '{{ template "slack.default.text" . }}'
  
  - name: 'pagerduty-critical'
    pagerduty_configs:
      - service_key: '<pagerduty-service-key>'
        send_resolved: true

templates:
  - '/etc/alertmanager/templates/*.tmpl'
```

---

## Логирование

### Структурированные логи

```python
# app/core/logging.py
import structlog
from structlog.stdlib import LoggerFactory
import logging

def configure_logging():
    structlog.configure(
        processors=[
            structlog.contextvars.merge_contextvars,
            structlog.processors.add_log_level,
            structlog.processors.TimeStamper(fmt="iso"),
            structlog.processors.StackInfoRenderer(),
            structlog.processors.format_exc_info,
            structlog.processors.JSONRenderer()
        ],
        wrapper_class=structlog.make_filtering_bound_logger(logging.INFO),
        context_class=dict,
        logger_factory=LoggerFactory(),
        cache_logger_on_first_use=True,
    )

logger = structlog.get_logger()

# Использование
logger.info(
    "Experiment created",
    experiment_id=str(experiment.id),
    user_id=str(user.id),
    model_type=request.model_type
)
```

### Сбор логов (Loki)

```bash
# Установка Loki + Promtail
helm repo add grafana https://grafana.github.io/helm-charts

helm install loki grafana/loki-stack \
  --namespace monitoring \
  --set promtail.enabled=true \
  --set loki.persistence.enabled=true \
  --set loki.persistence.size=50Gi
```

### Добавление Loki в Grafana

```yaml
# В values Grafana
datasources:
  datasources.yaml:
    apiVersion: 1
    datasources:
      - name: Loki
        type: loki
        url: http://loki:3100
        access: proxy
```

---

## Полная диаграмма мониторинга

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Complete Monitoring Stack                         │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                      Applications                             │  │
│  │  /metrics (Prometheus)          stdout (JSON logs)           │  │
│  │       │                              │                        │  │
│  └───────┼──────────────────────────────┼────────────────────────┘  │
│          │                              │                            │
│          ▼                              ▼                            │
│  ┌──────────────────┐          ┌──────────────────┐                │
│  │    Prometheus    │          │     Promtail     │                │
│  │  (сбор метрик)   │          │  (сбор логов)    │                │
│  └────────┬─────────┘          └────────┬─────────┘                │
│           │                             │                           │
│           │                             ▼                           │
│           │                    ┌──────────────────┐                │
│           │                    │      Loki        │                │
│           │                    │ (хранение логов) │                │
│           │                    └────────┬─────────┘                │
│           │                             │                           │
│           └───────────┬─────────────────┘                          │
│                       │                                             │
│                       ▼                                             │
│              ┌──────────────────┐                                  │
│              │     Grafana      │                                  │
│              │  • Дашборды      │                                  │
│              │  • Алерты        │                                  │
│              │  • Explore       │                                  │
│              └────────┬─────────┘                                  │
│                       │                                             │
│                       ▼                                             │
│              ┌──────────────────┐                                  │
│              │  AlertManager    │                                  │
│              │  → Slack         │                                  │
│              │  → PagerDuty     │                                  │
│              └──────────────────┘                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Чеклист

- [ ] Prometheus установлен через kube-prometheus-stack
- [ ] Grafana доступна и настроена
- [ ] ServiceMonitor созданы для всех сервисов
- [ ] Метрики экспортируются из приложений (/metrics)
- [ ] Дашборды созданы для ML Platform
- [ ] Алерты настроены (PrometheusRule)
- [ ] AlertManager отправляет уведомления в Slack
- [ ] Логи собираются через Loki
- [ ] Структурированное логирование в приложениях

---

## Следующие шаги

Мониторинг настроен! Теперь проведём Chaos Engineering:

➡️ [14. Chaos Engineering](./14-chaos-engineering.md)

