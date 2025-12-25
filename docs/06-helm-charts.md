# 06. Helm Charts

## Содержание
- [Что такое Helm?](#что-такое-helm)
- [Структура Helm Chart](#структура-helm-chart)
- [Создание чарта для BFF](#создание-чарта-для-bff)
- [Шаблоны и values](#шаблоны-и-values)
- [Helpers и именованные шаблоны](#helpers-и-именованные-шаблоны)
- [Чарты для всех сервисов](#чарты-для-всех-сервисов)
- [Umbrella Chart](#umbrella-chart)
- [Работа с Helm](#работа-с-helm)
- [Best Practices](#best-practices)

---

## Что такое Helm?

**Helm** — пакетный менеджер для Kubernetes. Позволяет упаковывать, версионировать и деплоить приложения.

### Зачем нужен Helm?

| Без Helm | С Helm |
|----------|--------|
| Много отдельных YAML-файлов | Один чарт со всеми ресурсами |
| Копирование файлов для разных окружений | Разные values файлы |
| Нет версионирования | Версии чартов |
| Сложный откат | `helm rollback` |
| Ручное управление зависимостями | Автоматические зависимости |

### Аналогия

- **apt/yum** для Linux = **Helm** для Kubernetes
- **package.json** = **Chart.yaml** + **values.yaml**
- **npm install** = **helm install**

### Основные концепции

| Термин | Описание |
|--------|----------|
| **Chart** | Пакет Helm (директория с манифестами и шаблонами) |
| **Release** | Установленный экземпляр чарта в кластере |
| **Repository** | Хранилище чартов (как npm registry) |
| **Values** | Конфигурационные значения для чарта |

---

## Установка Helm

```bash
# macOS
brew install helm

# Linux
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Windows (Chocolatey)
choco install kubernetes-helm

# Проверка
helm version
```

---

## Структура Helm Chart

```
helm/bff/
├── Chart.yaml              # Метаданные чарта
├── values.yaml             # Значения по умолчанию
├── values-dev.yaml         # Значения для dev окружения
├── values-prod.yaml        # Значения для production
├── templates/              # Шаблоны Kubernetes манифестов
│   ├── _helpers.tpl        # Вспомогательные шаблоны
│   ├── deployment.yaml     # Deployment
│   ├── service.yaml        # Service
│   ├── configmap.yaml      # ConfigMap
│   ├── secret.yaml         # Secret
│   ├── hpa.yaml            # HorizontalPodAutoscaler
│   ├── ingress.yaml        # Ingress (опционально)
│   └── NOTES.txt           # Сообщение после установки
├── charts/                 # Зависимости (подчарты)
└── .helmignore             # Игнорируемые файлы
```

### Chart.yaml

```yaml
# helm/bff/Chart.yaml
apiVersion: v2                    # Версия API Helm (v2 для Helm 3)
name: bff                         # Имя чарта
description: Backend For Frontend service for ML Platform
type: application                 # application или library
version: 1.0.0                    # Версия чарта (SemVer)
appVersion: "1.0.0"               # Версия приложения

# Зависимости (опционально)
dependencies: []

# Метаданные
maintainers:
  - name: Your Name
    email: you@example.com

keywords:
  - ml
  - api
  - fastapi

home: https://github.com/username/ml-platform
sources:
  - https://github.com/username/ml-platform
```

### values.yaml

```yaml
# helm/bff/values.yaml

# Количество реплик
replicaCount: 2

# Образ
image:
  repository: ghcr.io/username/ml-platform-bff
  tag: "1.0.0"
  pullPolicy: IfNotPresent

# Настройки сервиса
service:
  type: ClusterIP
  port: 80
  targetPort: 8000

# Ingress
ingress:
  enabled: false
  className: nginx
  hosts:
    - host: api.example.com
      paths:
        - path: /
          pathType: Prefix
  tls: []

# Ресурсы
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi

# Автомасштабирование
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80

# Probes
livenessProbe:
  httpGet:
    path: /health
    port: http
  initialDelaySeconds: 15
  periodSeconds: 20

readinessProbe:
  httpGet:
    path: /health
    port: http
  initialDelaySeconds: 5
  periodSeconds: 10

# Переменные окружения из ConfigMap
config:
  ENVIRONMENT: production
  LOG_LEVEL: INFO
  KAFKA_TOPIC: training-tasks

# Секреты (ссылки на External Secrets или Vault)
secrets:
  enabled: true
  # Если используем External Secrets
  externalSecret:
    enabled: true
    secretStoreRef: vault-backend
    target: bff-secrets
    data:
      - secretKey: DATABASE_URL
        remoteRef:
          key: ml-platform/bff
          property: database_url
      - secretKey: JWT_SECRET_KEY
        remoteRef:
          key: ml-platform/bff
          property: jwt_secret

# Node selector
nodeSelector: {}

# Tolerations
tolerations: []

# Affinity
affinity: {}

# Service Account
serviceAccount:
  create: true
  name: ""
  annotations: {}
```

---

## Создание чарта для BFF

### 1. Инициализация чарта

```bash
# Создание чарта с шаблонами по умолчанию
helm create helm/bff

# Структура будет создана автоматически
# Удалим ненужные файлы и настроим под наши нужды
```

### 2. templates/_helpers.tpl

```yaml
{{/* helm/bff/templates/_helpers.tpl */}}

{{/*
Expand the name of the chart.
*/}}
{{- define "bff.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Create a default fully qualified app name.
*/}}
{{- define "bff.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}

{{/*
Create chart name and version as used by the chart label.
*/}}
{{- define "bff.chart" -}}
{{- printf "%s-%s" .Chart.Name .Chart.Version | replace "+" "_" | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Common labels
*/}}
{{- define "bff.labels" -}}
helm.sh/chart: {{ include "bff.chart" . }}
{{ include "bff.selectorLabels" . }}
{{- if .Chart.AppVersion }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
{{- end }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}

{{/*
Selector labels
*/}}
{{- define "bff.selectorLabels" -}}
app.kubernetes.io/name: {{ include "bff.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}

{{/*
Create the name of the service account to use
*/}}
{{- define "bff.serviceAccountName" -}}
{{- if .Values.serviceAccount.create }}
{{- default (include "bff.fullname" .) .Values.serviceAccount.name }}
{{- else }}
{{- default "default" .Values.serviceAccount.name }}
{{- end }}
{{- end }}
```

### 3. templates/deployment.yaml

```yaml
{{/* helm/bff/templates/deployment.yaml */}}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "bff.fullname" . }}
  labels:
    {{- include "bff.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "bff.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      annotations:
        # Пересоздание подов при изменении ConfigMap
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
      labels:
        {{- include "bff.selectorLabels" . | nindent 8 }}
    spec:
      {{- if .Values.serviceAccount.create }}
      serviceAccountName: {{ include "bff.serviceAccountName" . }}
      {{- end }}
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: {{ .Values.service.targetPort }}
              protocol: TCP
          envFrom:
            - configMapRef:
                name: {{ include "bff.fullname" . }}-config
          {{- if .Values.secrets.enabled }}
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: {{ include "bff.fullname" . }}-secrets
                  key: DATABASE_URL
            - name: JWT_SECRET_KEY
              valueFrom:
                secretKeyRef:
                  name: {{ include "bff.fullname" . }}-secrets
                  key: JWT_SECRET_KEY
          {{- end }}
          livenessProbe:
            {{- toYaml .Values.livenessProbe | nindent 12 }}
          readinessProbe:
            {{- toYaml .Values.readinessProbe | nindent 12 }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
      {{- with .Values.nodeSelector }}
      nodeSelector:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.affinity }}
      affinity:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.tolerations }}
      tolerations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
```

### 4. templates/service.yaml

```yaml
{{/* helm/bff/templates/service.yaml */}}
apiVersion: v1
kind: Service
metadata:
  name: {{ include "bff.fullname" . }}
  labels:
    {{- include "bff.labels" . | nindent 4 }}
spec:
  type: {{ .Values.service.type }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: {{ .Values.service.targetPort }}
      protocol: TCP
      name: http
  selector:
    {{- include "bff.selectorLabels" . | nindent 4 }}
```

### 5. templates/configmap.yaml

```yaml
{{/* helm/bff/templates/configmap.yaml */}}
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "bff.fullname" . }}-config
  labels:
    {{- include "bff.labels" . | nindent 4 }}
data:
  {{- range $key, $value := .Values.config }}
  {{ $key }}: {{ $value | quote }}
  {{- end }}
```

### 6. templates/hpa.yaml

```yaml
{{/* helm/bff/templates/hpa.yaml */}}
{{- if .Values.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ include "bff.fullname" . }}
  labels:
    {{- include "bff.labels" . | nindent 4 }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include "bff.fullname" . }}
  minReplicas: {{ .Values.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}
  metrics:
    {{- if .Values.autoscaling.targetCPUUtilizationPercentage }}
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.targetCPUUtilizationPercentage }}
    {{- end }}
    {{- if .Values.autoscaling.targetMemoryUtilizationPercentage }}
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.targetMemoryUtilizationPercentage }}
    {{- end }}
{{- end }}
```

### 7. templates/ingress.yaml

```yaml
{{/* helm/bff/templates/ingress.yaml */}}
{{- if .Values.ingress.enabled -}}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "bff.fullname" . }}
  labels:
    {{- include "bff.labels" . | nindent 4 }}
  {{- with .Values.ingress.annotations }}
  annotations:
    {{- toYaml . | nindent 4 }}
  {{- end }}
spec:
  ingressClassName: {{ .Values.ingress.className }}
  {{- if .Values.ingress.tls }}
  tls:
    {{- range .Values.ingress.tls }}
    - hosts:
        {{- range .hosts }}
        - {{ . | quote }}
        {{- end }}
      secretName: {{ .secretName }}
    {{- end }}
  {{- end }}
  rules:
    {{- range .Values.ingress.hosts }}
    - host: {{ .host | quote }}
      http:
        paths:
          {{- range .paths }}
          - path: {{ .path }}
            pathType: {{ .pathType }}
            backend:
              service:
                name: {{ include "bff.fullname" $ }}
                port:
                  number: {{ $.Values.service.port }}
          {{- end }}
    {{- end }}
{{- end }}
```

### 8. templates/NOTES.txt

```
{{/* helm/bff/templates/NOTES.txt */}}
🚀 {{ .Chart.Name }} has been deployed!

Get the application URL:
{{- if .Values.ingress.enabled }}
{{- range $host := .Values.ingress.hosts }}
  http{{ if $.Values.ingress.tls }}s{{ end }}://{{ $host.host }}
{{- end }}
{{- else if contains "NodePort" .Values.service.type }}
  export NODE_PORT=$(kubectl get --namespace {{ .Release.Namespace }} -o jsonpath="{.spec.ports[0].nodePort}" services {{ include "bff.fullname" . }})
  export NODE_IP=$(kubectl get nodes --namespace {{ .Release.Namespace }} -o jsonpath="{.items[0].status.addresses[0].address}")
  echo http://$NODE_IP:$NODE_PORT
{{- else if contains "LoadBalancer" .Values.service.type }}
  NOTE: It may take a few minutes for the LoadBalancer IP to be available.
  Watch status: kubectl get --namespace {{ .Release.Namespace }} svc -w {{ include "bff.fullname" . }}
{{- else if contains "ClusterIP" .Values.service.type }}
  kubectl --namespace {{ .Release.Namespace }} port-forward svc/{{ include "bff.fullname" . }} 8080:{{ .Values.service.port }}
  Then visit: http://localhost:8080
{{- end }}

📊 Check the status:
  kubectl get pods -l "app.kubernetes.io/name={{ include "bff.name" . }}" -n {{ .Release.Namespace }}

📝 View logs:
  kubectl logs -l "app.kubernetes.io/name={{ include "bff.name" . }}" -n {{ .Release.Namespace }} -f
```

---

## Шаблоны и values

### Синтаксис шаблонов Helm

Helm использует Go templates. Основные конструкции:

```yaml
# Вставка значения
{{ .Values.replicaCount }}

# Вставка с отступом (nindent)
labels:
  {{- include "bff.labels" . | nindent 4 }}

# Условие
{{- if .Values.autoscaling.enabled }}
# ...
{{- end }}

# Цикл
{{- range .Values.ingress.hosts }}
- host: {{ .host }}
{{- end }}

# Цикл по map
{{- range $key, $value := .Values.config }}
{{ $key }}: {{ $value | quote }}
{{- end }}

# Значение по умолчанию
{{ .Values.image.tag | default .Chart.AppVersion }}

# Встроенные объекты
{{ .Release.Name }}        # Имя релиза
{{ .Release.Namespace }}   # Namespace
{{ .Chart.Name }}          # Имя чарта
{{ .Chart.Version }}       # Версия чарта

# Функции
{{ .Values.name | quote }}           # "value"
{{ .Values.name | upper }}           # VALUE
{{ .Values.name | lower }}           # value
{{ .Values.list | toYaml }}          # YAML формат
{{ .Values.name | b64enc }}          # Base64
{{ include "template" . }}           # Включение шаблона
```

### {{- vs {{

```yaml
# {{ оставляет пробелы/переносы
labels:
{{ include "bff.labels" . }}

# {{- убирает пробелы/переносы слева
labels:
{{- include "bff.labels" . }}

# -}} убирает справа
{{ include "bff.labels" . -}}
```

### nindent vs indent

```yaml
# nindent добавляет перенос строки + отступ
labels:
  {{- include "bff.labels" . | nindent 2 }}
# Результат:
# labels:
#   key: value
#   key2: value2

# indent добавляет только отступ
labels: {{ include "bff.labels" . | indent 2 }}
```

---

## Чарты для всех сервисов

### Frontend Chart

```yaml
# helm/frontend/values.yaml
replicaCount: 2

image:
  repository: ghcr.io/username/ml-platform-frontend
  tag: "1.0.0"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80
  targetPort: 80

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: ml-platform.example.com
      paths:
        - path: /
          pathType: Prefix

resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    cpu: 200m
    memory: 128Mi

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 5
  targetCPUUtilizationPercentage: 80
```

### Train Worker Chart

```yaml
# helm/train-worker/values.yaml
replicaCount: 2

image:
  repository: ghcr.io/username/ml-platform-train-worker
  tag: "1.0.0"
  pullPolicy: IfNotPresent

# Worker не имеет Service (не принимает трафик)
service:
  enabled: false

# Но имеет агрессивное автомасштабирование
autoscaling:
  enabled: true
  minReplicas: 1
  maxReplicas: 20
  targetCPUUtilizationPercentage: 70

# Больше ресурсов для ML
resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    cpu: 2000m
    memory: 4Gi

config:
  KAFKA_BOOTSTRAP_SERVERS: kafka:9092
  KAFKA_GROUP_ID: train-workers
  KAFKA_TOPIC: training-tasks

secrets:
  enabled: true
  externalSecret:
    enabled: true
    data:
      - secretKey: AWS_ACCESS_KEY_ID
        remoteRef:
          key: ml-platform/aws
          property: access_key_id
      - secretKey: AWS_SECRET_ACCESS_KEY
        remoteRef:
          key: ml-platform/aws
          property: secret_access_key
```

### Artifact Service Chart

```yaml
# helm/artifact-service/values.yaml
replicaCount: 2

image:
  repository: ghcr.io/username/ml-platform-artifact-service
  tag: "1.0.0"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80
  targetPort: 8001

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 256Mi

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 5
  targetCPUUtilizationPercentage: 80

config:
  AWS_REGION: us-east-1
  AWS_S3_BUCKET: ml-experiments-bucket
```

---

## Umbrella Chart

**Umbrella Chart** — чарт, который объединяет все сервисы в один пакет.

### Структура

```
helm/ml-platform/
├── Chart.yaml
├── values.yaml
├── values-dev.yaml
├── values-prod.yaml
└── charts/                  # Зависимости копируются сюда
```

### Chart.yaml

```yaml
# helm/ml-platform/Chart.yaml
apiVersion: v2
name: ml-platform
description: ML Experiments Platform - All services
type: application
version: 1.0.0
appVersion: "1.0.0"

dependencies:
  - name: frontend
    version: "1.0.0"
    repository: "file://../frontend"
    condition: frontend.enabled

  - name: bff
    version: "1.0.0"
    repository: "file://../bff"
    condition: bff.enabled

  - name: train-worker
    version: "1.0.0"
    repository: "file://../train-worker"
    condition: train-worker.enabled

  - name: artifact-service
    version: "1.0.0"
    repository: "file://../artifact-service"
    condition: artifact-service.enabled

  # Внешние зависимости
  - name: kafka
    version: "26.0.0"
    repository: "https://charts.bitnami.com/bitnami"
    condition: kafka.enabled

  - name: prometheus
    version: "25.0.0"
    repository: "https://prometheus-community.github.io/helm-charts"
    condition: prometheus.enabled
    alias: prometheus

  - name: grafana
    version: "7.0.0"
    repository: "https://grafana.github.io/helm-charts"
    condition: grafana.enabled
```

### values.yaml

```yaml
# helm/ml-platform/values.yaml

# Включение/выключение сервисов
frontend:
  enabled: true
  replicaCount: 2
  image:
    tag: "1.0.0"
  ingress:
    enabled: true
    hosts:
      - host: ml-platform.example.com
        paths:
          - path: /
            pathType: Prefix

bff:
  enabled: true
  replicaCount: 2
  image:
    tag: "1.0.0"
  ingress:
    enabled: true
    hosts:
      - host: ml-platform.example.com
        paths:
          - path: /api
            pathType: Prefix

train-worker:
  enabled: true
  replicaCount: 2
  image:
    tag: "1.0.0"
  autoscaling:
    enabled: true
    minReplicas: 1
    maxReplicas: 10

artifact-service:
  enabled: true
  replicaCount: 2
  image:
    tag: "1.0.0"

# Kafka
kafka:
  enabled: true
  replicaCount: 1
  persistence:
    enabled: true
    size: 10Gi

# Мониторинг
prometheus:
  enabled: true

grafana:
  enabled: true
  adminPassword: admin
```

### values-dev.yaml

```yaml
# helm/ml-platform/values-dev.yaml

frontend:
  replicaCount: 1
  resources:
    requests:
      cpu: 50m
      memory: 64Mi

bff:
  replicaCount: 1
  config:
    ENVIRONMENT: development
    LOG_LEVEL: DEBUG

train-worker:
  replicaCount: 1
  autoscaling:
    enabled: false

artifact-service:
  replicaCount: 1

kafka:
  replicaCount: 1
  persistence:
    enabled: false

prometheus:
  enabled: false

grafana:
  enabled: false
```

### values-prod.yaml

```yaml
# helm/ml-platform/values-prod.yaml

frontend:
  replicaCount: 3
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 500m
      memory: 256Mi

bff:
  replicaCount: 3
  config:
    ENVIRONMENT: production
    LOG_LEVEL: INFO
  autoscaling:
    enabled: true
    minReplicas: 3
    maxReplicas: 10

train-worker:
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 20

kafka:
  replicaCount: 3
  persistence:
    enabled: true
    size: 50Gi

prometheus:
  enabled: true

grafana:
  enabled: true
  persistence:
    enabled: true
```

---

## Работа с Helm

### Основные команды

```bash
# Добавление репозитория
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Поиск чартов
helm search repo kafka
helm search hub kafka  # Поиск в Artifact Hub

# Обновление зависимостей
helm dependency update ./helm/ml-platform
helm dependency build ./helm/ml-platform

# Просмотр сгенерированных манифестов (без установки)
helm template ml-platform ./helm/ml-platform -f ./helm/ml-platform/values-dev.yaml

# Проверка чарта
helm lint ./helm/ml-platform

# Установка
helm install ml-platform ./helm/ml-platform \
  --namespace ml-platform \
  --create-namespace \
  -f ./helm/ml-platform/values-prod.yaml

# Обновление
helm upgrade ml-platform ./helm/ml-platform \
  --namespace ml-platform \
  -f ./helm/ml-platform/values-prod.yaml

# Установка или обновление
helm upgrade --install ml-platform ./helm/ml-platform \
  --namespace ml-platform \
  --create-namespace \
  -f ./helm/ml-platform/values-prod.yaml

# Список релизов
helm list -n ml-platform

# История релиза
helm history ml-platform -n ml-platform

# Откат
helm rollback ml-platform 1 -n ml-platform

# Удаление
helm uninstall ml-platform -n ml-platform
```

### Отладка

```bash
# Сухой прогон (dry-run)
helm install ml-platform ./helm/ml-platform --dry-run --debug

# Просмотр значений релиза
helm get values ml-platform -n ml-platform

# Просмотр всех значений (включая defaults)
helm get values ml-platform -n ml-platform --all

# Просмотр манифестов установленного релиза
helm get manifest ml-platform -n ml-platform

# Просмотр заметок
helm get notes ml-platform -n ml-platform
```

---

## Best Practices

### 1. Версионирование

```yaml
# Используйте SemVer для версий чартов
version: 1.2.3

# Chart version меняется при изменении чарта
# AppVersion меняется при изменении приложения
```

### 2. Значения по умолчанию

```yaml
# Всегда указывайте разумные defaults в values.yaml
replicaCount: 1  # Не 0, не 100

# Используйте default в шаблонах
{{ .Values.image.tag | default .Chart.AppVersion }}
```

### 3. Документация values

```yaml
# values.yaml

# -- Number of replicas for the deployment
replicaCount: 2

# -- Image configuration
image:
  # -- Image repository
  repository: ghcr.io/username/app
  # -- Image tag (defaults to Chart.AppVersion)
  tag: ""
  # -- Image pull policy
  pullPolicy: IfNotPresent
```

### 4. Проверка обязательных значений

```yaml
# В шаблоне
{{- if not .Values.image.repository }}
{{- fail "image.repository is required" }}
{{- end }}
```

### 5. Конфигурация для разных окружений

```
values.yaml        # Defaults
values-dev.yaml    # Development
values-staging.yaml # Staging
values-prod.yaml   # Production
```

### 6. Использование .helmignore

```
# .helmignore
.git
.gitignore
*.md
!README.md
tests/
```

---

## Следующие шаги

Теперь у вас есть Helm-чарты для всех сервисов. В следующем разделе рассмотрим дополнительные Kubernetes-ресурсы:

➡️ [07. Kubernetes Configs](./07-kubernetes-configs.md) — ConfigMaps, HPA, Probes

---

## Чеклист

- [ ] Установлен Helm
- [ ] Создан чарт для Frontend
- [ ] Создан чарт для BFF
- [ ] Создан чарт для Train Worker
- [ ] Создан чарт для Artifact Service
- [ ] Создан Umbrella Chart (ml-platform)
- [ ] Созданы values файлы для dev и prod
- [ ] Чарты проходят `helm lint`
- [ ] Чарты успешно устанавливаются через `helm install`

