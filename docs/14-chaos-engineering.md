# 14. Chaos Engineering с Chaos Mesh

## Содержание
- [Что такое Chaos Engineering?](#что-такое-chaos-engineering)
- [Chaos Mesh](#chaos-mesh)
- [Установка Chaos Mesh](#установка-chaos-mesh)
- [Типы экспериментов](#типы-экспериментов)
- [Проведение экспериментов](#проведение-экспериментов)
- [Эксперимент для ML Platform](#эксперимент-для-ml-platform)
- [Анализ результатов](#анализ-результатов)
- [Best Practices](#best-practices)

---

## Что такое Chaos Engineering?

**Chaos Engineering** — дисциплина проведения экспериментов над распределённой системой для повышения уверенности в её способности выдерживать турбулентные условия.

### Зачем нужен Chaos Engineering?

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Без Chaos Engineering                            │
│                                                                     │
│  Разработка → Тестирование → Production → 💥 Неожиданный отказ     │
│                                                 │                   │
│                                                 ▼                   │
│                                    😱 Паника, простой, потери       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                    С Chaos Engineering                              │
│                                                                     │
│  Разработка → Тестирование → Chaos Testing → Production            │
│                                    │                                │
│                                    ▼                                │
│                    "Что если под упадёт?"                          │
│                    "Что если сеть замедлится?"                     │
│                    "Что если БД недоступна?"                       │
│                                    │                                │
│                                    ▼                                │
│                    🔧 Исправление слабых мест ДО production        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Принципы Chaos Engineering

1. **Определите стабильное состояние** — как выглядит "нормальная" работа системы
2. **Сформулируйте гипотезу** — "система должна продолжить работать если..."
3. **Введите реальные события** — отключение сервиса, сетевые задержки
4. **Проверьте гипотезу** — сравните поведение с ожидаемым
5. **Минимизируйте радиус поражения** — начинайте с малого

---

## Chaos Mesh

**Chaos Mesh** — платформа для Chaos Engineering в Kubernetes от PingCAP (создатели TiDB).

### Возможности

| Тип хаоса | Описание |
|-----------|----------|
| **PodChaos** | Убийство подов, сбой контейнеров |
| **NetworkChaos** | Задержки сети, потеря пакетов, partition |
| **StressChaos** | CPU/Memory stress |
| **IOChaos** | Задержки I/O, ошибки файловой системы |
| **TimeChaos** | Смещение времени |
| **DNSChaos** | Ошибки DNS |
| **HTTPChaos** | Ошибки HTTP, задержки |
| **JVMChaos** | Для Java приложений |

---

## Установка Chaos Mesh

### Через Helm

```bash
# Добавление репозитория
helm repo add chaos-mesh https://charts.chaos-mesh.org
helm repo update

# Установка
helm install chaos-mesh chaos-mesh/chaos-mesh \
  --namespace chaos-mesh \
  --create-namespace \
  --set chaosDaemon.runtime=containerd \
  --set chaosDaemon.socketPath=/run/containerd/containerd.sock
```

### Проверка установки

```bash
# Проверка подов
kubectl get pods -n chaos-mesh

# Должны быть:
# chaos-controller-manager-xxx
# chaos-daemon-xxx (на каждой ноде)
# chaos-dashboard-xxx
```

### Доступ к Dashboard

```bash
# Port forward
kubectl port-forward svc/chaos-dashboard -n chaos-mesh 2333:2333

# Открыть http://localhost:2333
```

### Создание токена для Dashboard

```bash
# Создание ServiceAccount
kubectl create serviceaccount chaos-admin -n chaos-mesh

# Привязка роли
kubectl create clusterrolebinding chaos-admin \
  --clusterrole=cluster-admin \
  --serviceaccount=chaos-mesh:chaos-admin

# Получение токена
kubectl create token chaos-admin -n chaos-mesh
```

---

## Типы экспериментов

### PodChaos — убийство подов

```yaml
# experiments/pod-kill.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: pod-kill-bff
  namespace: ml-platform
spec:
  action: pod-kill
  mode: one                    # one, all, fixed, fixed-percent, random-max-percent
  selector:
    namespaces:
      - ml-platform
    labelSelectors:
      app: bff
  duration: "30s"              # Длительность эксперимента
  scheduler:
    cron: "@every 5m"          # Периодический запуск (опционально)
```

### PodChaos — сбой контейнера

```yaml
# experiments/container-kill.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: container-kill-worker
  namespace: ml-platform
spec:
  action: container-kill
  mode: one
  selector:
    namespaces:
      - ml-platform
    labelSelectors:
      app: train-worker
  containerNames:
    - train-worker
  duration: "60s"
```

### NetworkChaos — сетевые задержки

```yaml
# experiments/network-delay.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: network-delay-bff
  namespace: ml-platform
spec:
  action: delay
  mode: all
  selector:
    namespaces:
      - ml-platform
    labelSelectors:
      app: bff
  delay:
    latency: "100ms"           # Задержка
    correlation: "50"          # Корреляция между пакетами
    jitter: "50ms"             # Вариация задержки
  duration: "2m"
```

### NetworkChaos — потеря пакетов

```yaml
# experiments/packet-loss.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: packet-loss-worker
  namespace: ml-platform
spec:
  action: loss
  mode: all
  selector:
    namespaces:
      - ml-platform
    labelSelectors:
      app: train-worker
  loss:
    loss: "25"                 # 25% потеря пакетов
    correlation: "50"
  duration: "2m"
```

### NetworkChaos — network partition

```yaml
# experiments/network-partition.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: partition-kafka
  namespace: ml-platform
spec:
  action: partition
  mode: all
  selector:
    namespaces:
      - ml-platform
    labelSelectors:
      app: bff
  direction: to
  target:
    selector:
      namespaces:
        - ml-platform
      labelSelectors:
        app: kafka
    mode: all
  duration: "1m"
```

### StressChaos — нагрузка на CPU/Memory

```yaml
# experiments/cpu-stress.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: StressChaos
metadata:
  name: cpu-stress-worker
  namespace: ml-platform
spec:
  mode: one
  selector:
    namespaces:
      - ml-platform
    labelSelectors:
      app: train-worker
  stressors:
    cpu:
      workers: 2               # Количество воркеров
      load: 80                 # 80% CPU нагрузка
  duration: "2m"
```

### StressChaos — Memory stress

```yaml
# experiments/memory-stress.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: StressChaos
metadata:
  name: memory-stress-bff
  namespace: ml-platform
spec:
  mode: one
  selector:
    namespaces:
      - ml-platform
    labelSelectors:
      app: bff
  stressors:
    memory:
      workers: 1
      size: "256MB"            # Выделить 256MB памяти
  duration: "1m"
```

### IOChaos — задержки I/O

```yaml
# experiments/io-delay.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: IOChaos
metadata:
  name: io-delay-artifact
  namespace: ml-platform
spec:
  action: latency
  mode: one
  selector:
    namespaces:
      - ml-platform
    labelSelectors:
      app: artifact-service
  volumePath: /app/data
  delay: "100ms"
  percent: 50                  # 50% операций с задержкой
  duration: "2m"
```

---

## Проведение экспериментов

### Workflow эксперимента

```yaml
# experiments/workflow-comprehensive.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: Workflow
metadata:
  name: ml-platform-chaos-test
  namespace: ml-platform
spec:
  entry: entry
  templates:
    - name: entry
      templateType: Serial      # Последовательное выполнение
      deadline: "30m"
      children:
        - network-delay
        - pod-kill
        - stress-test
    
    - name: network-delay
      templateType: NetworkChaos
      deadline: "5m"
      networkChaos:
        action: delay
        mode: all
        selector:
          namespaces:
            - ml-platform
          labelSelectors:
            app: bff
        delay:
          latency: "200ms"
        duration: "3m"
    
    - name: pod-kill
      templateType: PodChaos
      deadline: "5m"
      podChaos:
        action: pod-kill
        mode: one
        selector:
          namespaces:
            - ml-platform
          labelSelectors:
            app: train-worker
    
    - name: stress-test
      templateType: StressChaos
      deadline: "5m"
      stressChaos:
        mode: all
        selector:
          namespaces:
            - ml-platform
          labelSelectors:
            app: bff
        stressors:
          cpu:
            workers: 1
            load: 50
        duration: "3m"
```

---

## Эксперимент для ML Platform

### Гипотеза

> "Если один из Train Worker подов упадёт во время обучения, задача не должна быть потеряна и должна быть обработана другим воркером."

### Подготовка

```bash
# 1. Убедитесь что мониторинг работает
kubectl get pods -n monitoring

# 2. Откройте Grafana с дашбордом ML Platform
kubectl port-forward svc/prometheus-grafana -n monitoring 3000:80

# 3. Создайте несколько задач на обучение
curl -X POST http://localhost:8000/api/experiments \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "xxx", "model_type": "RandomForest"}'
```

### Эксперимент: Pod Kill

```yaml
# experiments/ml-platform/worker-pod-kill.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: worker-resilience-test
  namespace: ml-platform
  labels:
    experiment: worker-resilience
spec:
  action: pod-kill
  mode: one
  selector:
    namespaces:
      - ml-platform
    labelSelectors:
      app: train-worker
  duration: "30s"
```

### Запуск эксперимента

```bash
# Применение эксперимента
kubectl apply -f experiments/ml-platform/worker-pod-kill.yaml

# Наблюдение за подами
kubectl get pods -n ml-platform -w

# Проверка логов
kubectl logs -l app=train-worker -n ml-platform -f

# Проверка Kafka consumer lag
kubectl exec -it kafka-0 -n ml-platform -- \
  kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group train-workers
```

### Ожидаемый результат

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Ожидаемое поведение                              │
│                                                                     │
│  1. Worker pod убит                                                 │
│  2. Kubernetes обнаруживает падение (через readinessProbe)         │
│  3. Kafka rebalances consumer group                                 │
│  4. Другой worker берёт на себя партиции                           │
│  5. Kubernetes создаёт новый pod (replicas: 2)                     │
│  6. Новый pod присоединяется к consumer group                      │
│  7. Задачи обработаны без потерь                                   │
│                                                                     │
│  Время восстановления: < 1 минуты                                  │
│  Потеря данных: 0                                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Эксперимент: Network Partition (Kafka)

```yaml
# experiments/ml-platform/kafka-partition.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: kafka-partition-test
  namespace: ml-platform
  labels:
    experiment: kafka-resilience
spec:
  action: partition
  mode: all
  selector:
    namespaces:
      - ml-platform
    labelSelectors:
      app: train-worker
  direction: to
  target:
    selector:
      namespaces:
        - ml-platform
      labelSelectors:
        app: kafka
    mode: all
  duration: "30s"
```

### Гипотеза для Kafka partition

> "Если Train Worker теряет связь с Kafka на 30 секунд, он должен автоматически переподключиться после восстановления связи."

### Эксперимент: High Latency

```yaml
# experiments/ml-platform/high-latency.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: api-latency-test
  namespace: ml-platform
  labels:
    experiment: latency-tolerance
spec:
  action: delay
  mode: all
  selector:
    namespaces:
      - ml-platform
    labelSelectors:
      app: bff
  delay:
    latency: "500ms"
    jitter: "100ms"
  duration: "5m"
```

---

## Анализ результатов

### Метрики для анализа

```yaml
# Grafana queries для анализа эксперимента

# 1. Время восстановления (Recovery Time)
# Время от падения до полного восстановления
time() - (changes(up{app="train-worker"}[5m]) > 0)

# 2. Error rate во время эксперимента
sum(rate(http_requests_total{status=~"5.."}[1m])) 
/ sum(rate(http_requests_total[1m]))

# 3. Latency P99 во время эксперимента
histogram_quantile(0.99, 
  sum(rate(http_request_duration_seconds_bucket[1m])) by (le)
)

# 4. Kafka consumer lag
sum(kafka_consumergroup_lag{topic="training-tasks"})

# 5. Количество успешно обработанных задач
sum(increase(experiments_completed_total{status="success"}[5m]))
```

### Отчёт по эксперименту

```markdown
# Chaos Engineering Report: Worker Pod Kill

## Experiment Details
- **Date**: 2024-01-15
- **Duration**: 30 seconds
- **Target**: train-worker pods
- **Action**: pod-kill

## Hypothesis
"Если один из Train Worker подов упадёт во время обучения, 
задача не должна быть потеряна."

## Results
| Metric | Before | During | After |
|--------|--------|--------|-------|
| Active workers | 3 | 2 | 3 |
| Error rate | 0% | 0% | 0% |
| Kafka consumer lag | 0 | 5 | 0 |
| Tasks lost | 0 | 0 | 0 |

## Recovery Time
- Pod termination: 2s
- New pod creation: 15s
- Pod ready: 45s
- Total recovery: **62 seconds**

## Conclusion
✅ Hypothesis confirmed. No data loss occurred. 
Kafka consumer group rebalanced successfully.

## Recommendations
1. Consider reducing readiness probe initial delay
2. Add PodDisruptionBudget with minAvailable: 2
```

---

## Best Practices

### 1. Начинайте с малого

```yaml
# Сначала один под, короткое время
mode: one
duration: "10s"

# Потом увеличивайте
mode: fixed-percent
value: "50"
duration: "5m"
```

### 2. Используйте labels для таргетинга

```yaml
selector:
  labelSelectors:
    app: bff
    environment: staging    # Только staging!
```

### 3. Настройте alerts перед экспериментом

```yaml
# Алерт на время эксперимента отключён или снижен порог
annotations:
  chaos-experiment: "true"
```

### 4. Документируйте все эксперименты

```
experiments/
├── README.md              # Общее описание
├── reports/               # Отчёты
│   ├── 2024-01-15-pod-kill.md
│   └── 2024-01-16-network-delay.md
└── manifests/             # YAML манифесты
    ├── pod-kill.yaml
    └── network-delay.yaml
```

### 5. Автоматизируйте эксперименты

```yaml
# Schedule регулярные эксперименты
scheduler:
  cron: "0 3 * * 1"        # Каждый понедельник в 3:00
```

### 6. Используйте staging/canary environment

```bash
# Никогда не проводите первый эксперимент в production
kubectl config use-context staging-cluster
```

---

## Удаление эксперимента

```bash
# Удаление конкретного эксперимента
kubectl delete podchaos worker-resilience-test -n ml-platform

# Удаление всех экспериментов
kubectl delete podchaos,networkchaos,stresschaos --all -n ml-platform
```

---

## Чеклист для курса

Для выполнения требования курса "минимум один эксперимент Chaos Engineering":

- [x] Установлен Chaos Mesh
- [x] Создан эксперимент PodChaos (убийство пода)
- [x] Сформулирована гипотеза
- [x] Проведён эксперимент
- [x] Проанализированы результаты
- [x] Написан отчёт
- [ ] Выводы задокументированы

---

## Следующие шаги

Chaos Engineering завершён! Переходим к финальной документации:

➡️ [15. Финальная документация](./15-final-documentation.md)

