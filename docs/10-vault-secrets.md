# 10. HashiCorp Vault для управления секретами

## Содержание
- [Проблема управления секретами](#проблема-управления-секретами)
- [Что такое HashiCorp Vault?](#что-такое-hashicorp-vault)
- [Установка Vault в Kubernetes](#установка-vault-в-kubernetes)
- [Настройка Vault](#настройка-vault)
- [Интеграция с Kubernetes](#интеграция-с-kubernetes)
- [External Secrets Operator](#external-secrets-operator)
- [Vault Agent Injector](#vault-agent-injector)
- [Хранение секретов проекта](#хранение-секретов-проекта)
- [Best Practices](#best-practices)

---

## Проблема управления секретами

### Почему нельзя хранить секреты в Git?

```
❌ Плохо:
# values.yaml
database:
  password: "super-secret-password-123"

# .env в репозитории
DATABASE_URL=postgresql://user:password@host/db
```

**Проблемы:**
- Секреты видны всем с доступом к репозиторию
- Остаются в истории Git даже после удаления
- Нет аудита: кто и когда читал секреты
- Нет ротации: сложно менять секреты

### Почему Kubernetes Secrets недостаточно?

```yaml
# Kubernetes Secret хранит данные в base64 (НЕ шифрование!)
apiVersion: v1
kind: Secret
data:
  password: c3VwZXItc2VjcmV0  # echo "super-secret" | base64
```

**Проблемы:**
- Base64 — это не шифрование
- etcd хранит секреты в открытом виде (по умолчанию)
- Нет централизованного управления
- Нет аудита доступа

---

## Что такое HashiCorp Vault?

**Vault** — централизованная система управления секретами.

### Возможности

| Возможность | Описание |
|-------------|----------|
| Централизованное хранение | Все секреты в одном месте |
| Шифрование | Секреты шифруются перед сохранением |
| Динамические секреты | Генерация временных credentials |
| Аудит | Логирование всех операций |
| Ротация | Автоматическая смена секретов |
| Политики доступа | Тонкий контроль: кто что может читать |
| Интеграция с K8s | Нативная поддержка Kubernetes |

### Архитектура Vault

```
┌─────────────────────────────────────────────────────────────────────┐
│                         HashiCorp Vault                              │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                      Vault Server                            │   │
│  │                                                              │   │
│  │  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐    │   │
│  │  │  Auth Methods │   │Secret Engines│   │   Policies   │    │   │
│  │  │  • Kubernetes │   │  • KV v2     │   │  • path based│    │   │
│  │  │  • Token      │   │  • Database  │   │  • RBAC      │    │   │
│  │  │  • OIDC       │   │  • AWS       │   │              │    │   │
│  │  └──────────────┘   └──────────────┘   └──────────────┘    │   │
│  │                                                              │   │
│  │  ┌──────────────────────────────────────────────────────┐   │   │
│  │  │                   Storage Backend                     │   │   │
│  │  │                  (Consul, etcd, file)                 │   │   │
│  │  └──────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                         Clients                               │  │
│  │                                                               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │  │
│  │  │   BFF    │  │  Worker  │  │ External │  │   CLI    │     │  │
│  │  │   Pod    │  │   Pod    │  │ Secrets  │  │          │     │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘     │  │
│  │                                                               │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Основные концепции

| Концепция | Описание |
|-----------|----------|
| **Secret Engine** | Механизм хранения секретов (KV, database, AWS) |
| **Auth Method** | Способ аутентификации (token, kubernetes, OIDC) |
| **Policy** | Правила доступа к путям секретов |
| **Token** | Идентификатор для доступа к Vault |
| **Lease** | Срок жизни секрета |

---

## Установка Vault в Kubernetes

### Через Helm

```bash
# Добавление репозитория
helm repo add hashicorp https://helm.releases.hashicorp.com
helm repo update

# Установка Vault (dev mode для обучения)
helm install vault hashicorp/vault \
  --namespace vault \
  --create-namespace \
  --set "server.dev.enabled=true" \
  --set "injector.enabled=true"
```

### Production установка

```yaml
# helm/vault-values.yaml
server:
  dev:
    enabled: false
  
  ha:
    enabled: true
    replicas: 3
    raft:
      enabled: true
      setNodeId: true
  
  dataStorage:
    enabled: true
    size: 10Gi
    storageClass: "standard"
  
  auditStorage:
    enabled: true
    size: 10Gi
  
  ingress:
    enabled: true
    hosts:
      - host: vault.example.com
    tls:
      - secretName: vault-tls
        hosts:
          - vault.example.com

injector:
  enabled: true
  replicas: 2
  
ui:
  enabled: true
```

```bash
helm install vault hashicorp/vault \
  --namespace vault \
  --create-namespace \
  -f helm/vault-values.yaml
```

### Инициализация Vault (production)

```bash
# Инициализация (только один раз!)
kubectl exec -it vault-0 -n vault -- vault operator init

# Сохраните ключи unseal и root token в безопасном месте!
# Unseal Key 1: xxxxx
# Unseal Key 2: xxxxx
# Unseal Key 3: xxxxx
# Unseal Key 4: xxxxx
# Unseal Key 5: xxxxx
# Initial Root Token: hvs.xxxxx

# Unseal (нужно 3 из 5 ключей)
kubectl exec -it vault-0 -n vault -- vault operator unseal <key1>
kubectl exec -it vault-0 -n vault -- vault operator unseal <key2>
kubectl exec -it vault-0 -n vault -- vault operator unseal <key3>
```

### Проверка статуса

```bash
# Статус Vault
kubectl exec -it vault-0 -n vault -- vault status

# Доступ к UI
kubectl port-forward svc/vault -n vault 8200:8200
# Открыть http://localhost:8200
```

---

## Настройка Vault

### Включение KV Secret Engine

```bash
# Подключение к Vault
kubectl exec -it vault-0 -n vault -- /bin/sh

# Логин (в dev mode токен = root)
vault login root

# Включение KV v2 engine
vault secrets enable -path=secret kv-v2

# Или через API
vault secrets enable -path=ml-platform kv-v2
```

### Создание секретов

```bash
# Создание секрета
vault kv put ml-platform/bff \
  database_url="postgresql://user:pass@postgres:5432/mlplatform" \
  jwt_secret="super-secret-jwt-key" \
  kafka_password="kafka-password"

# Создание секретов для AWS
vault kv put ml-platform/aws \
  access_key_id="AKIAXXXXXXXXXX" \
  secret_access_key="xxxxxxxxxxxxxxxxxxxxxxxx" \
  region="us-east-1" \
  s3_bucket="ml-experiments-bucket"

# Чтение секрета
vault kv get ml-platform/bff

# Чтение конкретного поля
vault kv get -field=database_url ml-platform/bff
```

### Структура секретов

```
ml-platform/
├── bff
│   ├── database_url
│   ├── jwt_secret
│   └── kafka_password
├── aws
│   ├── access_key_id
│   ├── secret_access_key
│   ├── region
│   └── s3_bucket
├── train-worker
│   └── # наследует aws
└── artifact-service
    └── # наследует aws
```

---

## Интеграция с Kubernetes

### Настройка Kubernetes Auth Method

```bash
# Включение kubernetes auth
vault auth enable kubernetes

# Настройка (из пода Vault)
vault write auth/kubernetes/config \
  kubernetes_host="https://$KUBERNETES_PORT_443_TCP_ADDR:443" \
  token_reviewer_jwt="$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)" \
  kubernetes_ca_cert=@/var/run/secrets/kubernetes.io/serviceaccount/ca.crt \
  issuer="https://kubernetes.default.svc.cluster.local"
```

### Создание политик

```bash
# Политика для BFF
vault policy write bff-policy - <<EOF
path "ml-platform/data/bff" {
  capabilities = ["read"]
}

path "ml-platform/data/aws" {
  capabilities = ["read"]
}
EOF

# Политика для Train Worker
vault policy write train-worker-policy - <<EOF
path "ml-platform/data/aws" {
  capabilities = ["read"]
}

path "ml-platform/data/train-worker" {
  capabilities = ["read"]
}
EOF
```

### Создание ролей

```bash
# Роль для BFF
vault write auth/kubernetes/role/bff \
  bound_service_account_names=bff \
  bound_service_account_namespaces=ml-platform \
  policies=bff-policy \
  ttl=24h

# Роль для Train Worker
vault write auth/kubernetes/role/train-worker \
  bound_service_account_names=train-worker \
  bound_service_account_namespaces=ml-platform \
  policies=train-worker-policy \
  ttl=24h
```

---

## External Secrets Operator

**External Secrets Operator (ESO)** — оператор, который синхронизирует секреты из внешних хранилищ (Vault, AWS SM) в Kubernetes Secrets.

### Установка ESO

```bash
helm repo add external-secrets https://charts.external-secrets.io
helm repo update

helm install external-secrets external-secrets/external-secrets \
  --namespace external-secrets \
  --create-namespace
```

### Настройка SecretStore

```yaml
# k8s/external-secrets/secret-store.yaml
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: vault-backend
  namespace: ml-platform
spec:
  provider:
    vault:
      server: "http://vault.vault:8200"
      path: "ml-platform"
      version: "v2"
      auth:
        kubernetes:
          mountPath: "kubernetes"
          role: "bff"
          serviceAccountRef:
            name: "bff"
```

### Создание ExternalSecret

```yaml
# k8s/external-secrets/bff-external-secret.yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: bff-secrets
  namespace: ml-platform
spec:
  refreshInterval: "15m"     # Как часто синхронизировать
  
  secretStoreRef:
    kind: SecretStore
    name: vault-backend
  
  target:
    name: bff-secrets        # Имя создаваемого K8s Secret
    creationPolicy: Owner
  
  data:
    # Маппинг: секрет в K8s ← путь в Vault
    - secretKey: DATABASE_URL
      remoteRef:
        key: bff
        property: database_url
    
    - secretKey: JWT_SECRET_KEY
      remoteRef:
        key: bff
        property: jwt_secret
    
    - secretKey: KAFKA_PASSWORD
      remoteRef:
        key: bff
        property: kafka_password
```

### ExternalSecret для AWS credentials

```yaml
# k8s/external-secrets/aws-external-secret.yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: aws-secrets
  namespace: ml-platform
spec:
  refreshInterval: "15m"
  
  secretStoreRef:
    kind: SecretStore
    name: vault-backend
  
  target:
    name: aws-secrets
    creationPolicy: Owner
  
  data:
    - secretKey: AWS_ACCESS_KEY_ID
      remoteRef:
        key: aws
        property: access_key_id
    
    - secretKey: AWS_SECRET_ACCESS_KEY
      remoteRef:
        key: aws
        property: secret_access_key
    
    - secretKey: AWS_REGION
      remoteRef:
        key: aws
        property: region
    
    - secretKey: AWS_S3_BUCKET
      remoteRef:
        key: aws
        property: s3_bucket
```

### Использование в Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bff
spec:
  template:
    spec:
      serviceAccountName: bff
      containers:
        - name: bff
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: bff-secrets     # Создан ExternalSecret
                  key: DATABASE_URL
            - name: JWT_SECRET_KEY
              valueFrom:
                secretKeyRef:
                  name: bff-secrets
                  key: JWT_SECRET_KEY
```

### Проверка синхронизации

```bash
# Статус ExternalSecret
kubectl get externalsecret -n ml-platform

# Детали
kubectl describe externalsecret bff-secrets -n ml-platform

# Проверка созданного Secret
kubectl get secret bff-secrets -n ml-platform -o yaml
```

---

## Vault Agent Injector

Альтернативный способ — Vault Agent Injector. Внедряет секреты напрямую в поды.

### Как работает

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Vault Agent Injector                              │
│                                                                     │
│  1. Pod создаётся с аннотациями                                     │
│                    │                                                │
│                    ▼                                                │
│  2. Mutating Webhook добавляет init-контейнер                       │
│                    │                                                │
│                    ▼                                                │
│  3. Vault Agent получает секреты и записывает в файл               │
│                    │                                                │
│                    ▼                                                │
│  4. Приложение читает секреты из файла                             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Deployment с Vault Agent

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bff
spec:
  template:
    metadata:
      annotations:
        # Включение Vault Agent
        vault.hashicorp.com/agent-inject: "true"
        vault.hashicorp.com/role: "bff"
        
        # Секреты для внедрения
        vault.hashicorp.com/agent-inject-secret-config: "ml-platform/data/bff"
        
        # Шаблон для файла секретов
        vault.hashicorp.com/agent-inject-template-config: |
          {{- with secret "ml-platform/data/bff" -}}
          DATABASE_URL={{ .Data.data.database_url }}
          JWT_SECRET_KEY={{ .Data.data.jwt_secret }}
          {{- end }}
    spec:
      serviceAccountName: bff
      containers:
        - name: bff
          # Секреты доступны в /vault/secrets/config
          command: ["sh", "-c", "source /vault/secrets/config && python -m app.main"]
```

### Сравнение ESO и Vault Agent

| Критерий | External Secrets | Vault Agent |
|----------|-----------------|-------------|
| Как работает | Создаёт K8s Secret | Внедряет в под |
| Сложность | Проще | Сложнее |
| Обновление | По расписанию | При рестарте пода |
| Формат | K8s Secret (env, volume) | Файл в поде |
| Зависимость | Только ESO | Vault Agent sidecar |

**Рекомендация:** Используйте External Secrets Operator для большинства случаев.

---

## Хранение секретов проекта

### Полная настройка для ML Platform

```bash
# 1. Создание секретов в Vault

# BFF секреты
vault kv put ml-platform/bff \
  database_url="postgresql://mluser:$(openssl rand -base64 32)@postgres:5432/mlplatform" \
  jwt_secret="$(openssl rand -base64 64)" \
  jwt_algorithm="HS256" \
  jwt_expiration_minutes="60"

# AWS секреты
vault kv put ml-platform/aws \
  access_key_id="AKIAXXXXXXXXXXXXXXXXXX" \
  secret_access_key="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx" \
  region="us-east-1" \
  s3_bucket="ml-experiments-bucket"

# Kafka секреты
vault kv put ml-platform/kafka \
  bootstrap_servers="kafka:9092" \
  username="kafka-user" \
  password="$(openssl rand -base64 32)"

# 2. Создание политик

vault policy write ml-platform-bff - <<EOF
path "ml-platform/data/bff" {
  capabilities = ["read"]
}
path "ml-platform/data/kafka" {
  capabilities = ["read"]
}
EOF

vault policy write ml-platform-worker - <<EOF
path "ml-platform/data/aws" {
  capabilities = ["read"]
}
path "ml-platform/data/kafka" {
  capabilities = ["read"]
}
EOF

vault policy write ml-platform-artifact - <<EOF
path "ml-platform/data/aws" {
  capabilities = ["read"]
}
EOF

# 3. Создание ролей

vault write auth/kubernetes/role/bff \
  bound_service_account_names=bff \
  bound_service_account_namespaces=ml-platform \
  policies=ml-platform-bff \
  ttl=24h

vault write auth/kubernetes/role/train-worker \
  bound_service_account_names=train-worker \
  bound_service_account_namespaces=ml-platform \
  policies=ml-platform-worker \
  ttl=24h

vault write auth/kubernetes/role/artifact-service \
  bound_service_account_names=artifact-service \
  bound_service_account_namespaces=ml-platform \
  policies=ml-platform-artifact \
  ttl=24h
```

### ClusterSecretStore (для всех namespaces)

```yaml
# k8s/external-secrets/cluster-secret-store.yaml
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: vault-backend
spec:
  provider:
    vault:
      server: "http://vault.vault:8200"
      path: "ml-platform"
      version: "v2"
      auth:
        kubernetes:
          mountPath: "kubernetes"
          role: "external-secrets"
          serviceAccountRef:
            name: "external-secrets"
            namespace: "external-secrets"
```

### Helm интеграция

```yaml
# helm/bff/values.yaml
secrets:
  enabled: true
  externalSecret:
    enabled: true
    refreshInterval: "15m"
    secretStoreRef:
      kind: SecretStore
      name: vault-backend
    data:
      - secretKey: DATABASE_URL
        remoteRef:
          key: bff
          property: database_url
      - secretKey: JWT_SECRET_KEY
        remoteRef:
          key: bff
          property: jwt_secret
```

```yaml
# helm/bff/templates/external-secret.yaml
{{- if .Values.secrets.externalSecret.enabled }}
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: {{ include "bff.fullname" . }}-secrets
spec:
  refreshInterval: {{ .Values.secrets.externalSecret.refreshInterval }}
  secretStoreRef:
    {{- toYaml .Values.secrets.externalSecret.secretStoreRef | nindent 4 }}
  target:
    name: {{ include "bff.fullname" . }}-secrets
    creationPolicy: Owner
  data:
    {{- toYaml .Values.secrets.externalSecret.data | nindent 4 }}
{{- end }}
```

---

## Best Practices

### 1. Не используйте root token в production

```bash
# Создайте отдельные токены с ограниченными правами
vault token create -policy=ml-platform-admin -ttl=8h
```

### 2. Включите audit log

```bash
vault audit enable file file_path=/vault/audit/audit.log
```

### 3. Используйте короткий TTL для токенов

```bash
vault write auth/kubernetes/role/bff \
  ttl=1h \
  max_ttl=4h
```

### 4. Ротация секретов

```bash
# Регулярно обновляйте секреты
vault kv put ml-platform/bff \
  database_url="new-connection-string" \
  jwt_secret="$(openssl rand -base64 64)"
```

### 5. Минимальные права (Principle of Least Privilege)

```bash
# Каждый сервис имеет доступ только к своим секретам
path "ml-platform/data/bff" {
  capabilities = ["read"]  # Только чтение
}
```

### 6. Sealed Secrets для bootstrap

Для начальных секретов (Vault root token) используйте Sealed Secrets:

```bash
# Установка kubeseal
brew install kubeseal

# Создание sealed secret
kubectl create secret generic vault-init \
  --from-literal=root-token=hvs.xxxx \
  --dry-run=client -o yaml | kubeseal > sealed-vault-init.yaml
```

---

## Диаграмма итоговой архитектуры

```
┌─────────────────────────────────────────────────────────────────────┐
│                   Secrets Management Architecture                    │
│                                                                     │
│   ┌───────────────────────────────────────────────────────────┐    │
│   │                    HashiCorp Vault                         │    │
│   │   ┌─────────────────────────────────────────────────────┐ │    │
│   │   │ ml-platform/bff     │ ml-platform/aws              │ │    │
│   │   │ • database_url      │ • access_key_id              │ │    │
│   │   │ • jwt_secret        │ • secret_access_key          │ │    │
│   │   └─────────────────────┴──────────────────────────────┘ │    │
│   └────────────────────────────┬──────────────────────────────┘    │
│                                │                                    │
│                                ▼                                    │
│   ┌────────────────────────────────────────────────────────────┐   │
│   │              External Secrets Operator                      │   │
│   │                                                             │   │
│   │   ExternalSecret (bff)  →  K8s Secret (bff-secrets)        │   │
│   │   ExternalSecret (aws)  →  K8s Secret (aws-secrets)        │   │
│   └────────────────────────────────────────────────────────────┘   │
│                                │                                    │
│                                ▼                                    │
│   ┌────────────────────────────────────────────────────────────┐   │
│   │                    Kubernetes Pods                          │   │
│   │                                                             │   │
│   │   BFF Pod                Train Worker Pod                   │   │
│   │   ┌─────────────────┐    ┌─────────────────┐              │   │
│   │   │ env:            │    │ env:            │              │   │
│   │   │  DATABASE_URL   │    │  AWS_ACCESS_KEY │              │   │
│   │   │  JWT_SECRET     │    │  AWS_SECRET     │              │   │
│   │   └─────────────────┘    └─────────────────┘              │   │
│   └────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Следующие шаги

Секреты настроены! Теперь настроим безопасность приложения:

➡️ [11. Security: HTTPS, JWT, RBAC](./11-security-https-jwt.md)

---

## Чеклист

- [ ] Установлен Vault в кластере
- [ ] Настроен Kubernetes auth method
- [ ] Созданы секреты для всех сервисов
- [ ] Созданы политики доступа
- [ ] Созданы роли для ServiceAccounts
- [ ] Установлен External Secrets Operator
- [ ] Созданы SecretStore и ExternalSecrets
- [ ] Проверена синхронизация секретов
- [ ] Секреты доступны в подах

