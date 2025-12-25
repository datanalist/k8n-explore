# 11. Безопасность: HTTPS, JWT, RBAC

## Содержание
- [Обзор безопасности](#обзор-безопасности)
- [HTTPS и TLS](#https-и-tls)
- [JWT аутентификация](#jwt-аутентификация)
- [Kubernetes RBAC](#kubernetes-rbac)
- [Network Policies](#network-policies)
- [Pod Security](#pod-security)
- [Security Best Practices](#security-best-practices)

---

## Обзор безопасности

### Уровни безопасности

```
┌─────────────────────────────────────────────────────────────────────┐
│                      Security Layers                                 │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 1. Network Security (HTTPS, TLS, Network Policies)          │   │
│  │    └── Шифрование трафика, изоляция сетей                   │   │
│  ├─────────────────────────────────────────────────────────────┤   │
│  │ 2. Authentication (JWT, OAuth, ServiceAccount)              │   │
│  │    └── Кто вы?                                              │   │
│  ├─────────────────────────────────────────────────────────────┤   │
│  │ 3. Authorization (RBAC, Policies)                           │   │
│  │    └── Что вы можете делать?                                │   │
│  ├─────────────────────────────────────────────────────────────┤   │
│  │ 4. Pod Security (SecurityContext, PodSecurityPolicy)        │   │
│  │    └── Ограничения на уровне контейнера                     │   │
│  ├─────────────────────────────────────────────────────────────┤   │
│  │ 5. Secrets Management (Vault)                               │   │
│  │    └── Безопасное хранение credentials                      │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## HTTPS и TLS

### Зачем нужен HTTPS?

- **Шифрование** — данные нельзя прочитать при перехвате
- **Целостность** — данные нельзя изменить
- **Аутентификация** — подтверждение подлинности сервера

### Cert-Manager

**Cert-Manager** — контроллер для автоматического получения и обновления TLS сертификатов.

#### Установка

```bash
# Через Helm
helm repo add jetstack https://charts.jetstack.io
helm repo update

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set installCRDs=true
```

#### ClusterIssuer для Let's Encrypt

```yaml
# k8s/cert-manager/cluster-issuer.yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    email: admin@example.com
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-prod-account-key
    solvers:
      - http01:
          ingress:
            class: nginx

---
# Для тестирования (не имеет лимитов)
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    email: admin@example.com
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-staging-account-key
    solvers:
      - http01:
          ingress:
            class: nginx
```

#### Ingress с автоматическим TLS

```yaml
# k8s/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ml-platform-ingress
  namespace: ml-platform
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "100m"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - ml-platform.example.com
        - api.ml-platform.example.com
      secretName: ml-platform-tls    # Cert-manager создаст автоматически
  rules:
    - host: ml-platform.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
    - host: api.ml-platform.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: bff
                port:
                  number: 80
```

#### Проверка сертификата

```bash
# Статус Certificate
kubectl get certificate -n ml-platform

# Детали
kubectl describe certificate ml-platform-tls -n ml-platform

# Проверка TLS
curl -v https://ml-platform.example.com
```

---

## JWT аутентификация

### Что такое JWT?

**JWT (JSON Web Token)** — стандарт для создания токенов доступа.

```
┌─────────────────────────────────────────────────────────────────────┐
│                         JWT Structure                                │
│                                                                     │
│  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.                             │
│  eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4iLCJpYXQiOjE1MTYyMzkwMjJ9.│
│  SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c                       │
│  \_____________/\____________________________/\___________________/ │
│      Header              Payload                  Signature         │
│                                                                     │
│  Header:   {"alg": "HS256", "typ": "JWT"}                          │
│  Payload:  {"sub": "user123", "name": "John", "iat": 1516239022}   │
│  Signature: HMACSHA256(header + "." + payload, secret)             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### JWT Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                         JWT Authentication Flow                      │
│                                                                     │
│  1. Login                                                           │
│     Client ──── POST /auth/login ────▶ BFF                         │
│                 {email, password}                                   │
│                                                                     │
│  2. Token Generation                                                │
│     BFF ─────── Verify credentials ────▶ PostgreSQL                │
│     BFF ─────── Generate JWT ───────────▶                          │
│                                                                     │
│  3. Response                                                        │
│     Client ◀─── {access_token, refresh_token} ─── BFF              │
│                                                                     │
│  4. Authenticated Request                                           │
│     Client ──── GET /api/experiments ────▶ BFF                     │
│                 Authorization: Bearer <token>                       │
│                                                                     │
│  5. Token Verification                                              │
│     BFF ─────── Verify JWT signature                               │
│     BFF ─────── Check expiration                                   │
│     BFF ─────── Extract user from payload                          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Реализация в FastAPI

```python
# app/core/security.py
from datetime import datetime, timedelta
from typing import Optional
from jose import JWTError, jwt
from passlib.context import CryptContext
from pydantic import BaseModel

# Настройки
SECRET_KEY = "your-secret-key"  # Из Vault!
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 60

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")


class TokenData(BaseModel):
    user_id: str
    email: str
    exp: datetime


def verify_password(plain_password: str, hashed_password: str) -> bool:
    """Проверка пароля"""
    return pwd_context.verify(plain_password, hashed_password)


def get_password_hash(password: str) -> str:
    """Хеширование пароля"""
    return pwd_context.hash(password)


def create_access_token(data: dict, expires_delta: Optional[timedelta] = None) -> str:
    """Создание JWT токена"""
    to_encode = data.copy()
    
    if expires_delta:
        expire = datetime.utcnow() + expires_delta
    else:
        expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    
    to_encode.update({"exp": expire})
    encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
    
    return encoded_jwt


def verify_token(token: str) -> Optional[TokenData]:
    """Верификация JWT токена"""
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user_id: str = payload.get("sub")
        email: str = payload.get("email")
        exp: datetime = datetime.fromtimestamp(payload.get("exp"))
        
        if user_id is None:
            return None
        
        return TokenData(user_id=user_id, email=email, exp=exp)
    except JWTError:
        return None
```

### FastAPI Middleware

```python
# app/api/deps.py
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from app.core.security import verify_token
from app.models.user import User
from app.core.database import get_db

security = HTTPBearer()


async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db = Depends(get_db)
) -> User:
    """Dependency для получения текущего пользователя"""
    
    token = credentials.credentials
    token_data = verify_token(token)
    
    if token_data is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired token",
            headers={"WWW-Authenticate": "Bearer"},
        )
    
    user = await db.query(User).filter(User.id == token_data.user_id).first()
    
    if user is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="User not found",
        )
    
    return user
```

### API endpoints

```python
# app/api/auth.py
from fastapi import APIRouter, Depends, HTTPException, status
from app.core.security import verify_password, create_access_token, get_password_hash
from app.schemas.auth import LoginRequest, TokenResponse, RegisterRequest
from datetime import timedelta

router = APIRouter(prefix="/auth", tags=["auth"])


@router.post("/login", response_model=TokenResponse)
async def login(request: LoginRequest, db = Depends(get_db)):
    """Вход пользователя"""
    
    # Поиск пользователя
    user = await db.query(User).filter(User.email == request.email).first()
    
    if not user or not verify_password(request.password, user.password_hash):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect email or password",
        )
    
    # Создание токена
    access_token = create_access_token(
        data={"sub": str(user.id), "email": user.email},
        expires_delta=timedelta(minutes=60)
    )
    
    return TokenResponse(
        access_token=access_token,
        token_type="bearer",
        expires_in=3600
    )


@router.post("/register", status_code=status.HTTP_201_CREATED)
async def register(request: RegisterRequest, db = Depends(get_db)):
    """Регистрация нового пользователя"""
    
    # Проверка существования
    existing = await db.query(User).filter(User.email == request.email).first()
    if existing:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Email already registered",
        )
    
    # Создание пользователя
    user = User(
        email=request.email,
        password_hash=get_password_hash(request.password)
    )
    db.add(user)
    await db.commit()
    
    return {"message": "User created successfully"}


@router.get("/me")
async def get_me(current_user: User = Depends(get_current_user)):
    """Получение информации о текущем пользователе"""
    return {
        "id": str(current_user.id),
        "email": current_user.email,
        "created_at": current_user.created_at
    }
```

### Защита endpoints

```python
# app/api/experiments.py
from fastapi import APIRouter, Depends
from app.api.deps import get_current_user
from app.models.user import User

router = APIRouter(prefix="/experiments", tags=["experiments"])


@router.get("/")
async def list_experiments(
    current_user: User = Depends(get_current_user)  # Требует аутентификации
):
    """Список экспериментов текущего пользователя"""
    # current_user доступен и верифицирован
    experiments = await get_user_experiments(current_user.id)
    return experiments


@router.post("/")
async def create_experiment(
    request: CreateExperimentRequest,
    current_user: User = Depends(get_current_user)
):
    """Создание нового эксперимента"""
    experiment = await create_experiment_for_user(current_user.id, request)
    return experiment
```

---

## Kubernetes RBAC

### Что такое RBAC?

**RBAC (Role-Based Access Control)** — управление доступом на основе ролей.

### Основные объекты

| Объект | Scope | Описание |
|--------|-------|----------|
| Role | Namespace | Права в конкретном namespace |
| ClusterRole | Cluster | Права во всём кластере |
| RoleBinding | Namespace | Связывает Role с пользователем |
| ClusterRoleBinding | Cluster | Связывает ClusterRole с пользователем |

### ServiceAccount

```yaml
# k8s/rbac/service-account.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: bff
  namespace: ml-platform
  annotations:
    # Для External Secrets
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789:role/ml-platform-bff
```

### Role и RoleBinding

```yaml
# k8s/rbac/bff-role.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: bff-role
  namespace: ml-platform
rules:
  # Доступ к ConfigMaps (чтение)
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list", "watch"]
  
  # Доступ к Secrets (чтение)
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get"]
    resourceNames: ["bff-secrets"]  # Только конкретный secret

---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: bff-role-binding
  namespace: ml-platform
subjects:
  - kind: ServiceAccount
    name: bff
    namespace: ml-platform
roleRef:
  kind: Role
  name: bff-role
  apiGroup: rbac.authorization.k8s.io
```

### ClusterRole для мониторинга

```yaml
# k8s/rbac/prometheus-role.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus
rules:
  - apiGroups: [""]
    resources:
      - nodes
      - nodes/proxy
      - services
      - endpoints
      - pods
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources:
      - configmaps
    verbs: ["get"]
  - nonResourceURLs: ["/metrics"]
    verbs: ["get"]

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: prometheus
subjects:
  - kind: ServiceAccount
    name: prometheus
    namespace: monitoring
roleRef:
  kind: ClusterRole
  name: prometheus
  apiGroup: rbac.authorization.k8s.io
```

---

## Network Policies

### Default Deny

```yaml
# k8s/network-policies/default-deny.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: ml-platform
spec:
  podSelector: {}    # Все поды в namespace
  policyTypes:
    - Ingress
    - Egress
```

### Allow specific traffic

```yaml
# k8s/network-policies/bff-policy.yaml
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
  
  ingress:
    # От Ingress Controller
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
      ports:
        - protocol: TCP
          port: 8000
  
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
    
    # К Artifact Service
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

---

## Pod Security

### SecurityContext

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bff
spec:
  template:
    spec:
      # Pod-level security
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
      
      containers:
        - name: bff
          # Container-level security
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          
          # Примонтировать tmp для записи
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      
      volumes:
        - name: tmp
          emptyDir: {}
```

### Pod Security Standards

```yaml
# k8s/pod-security/namespace-labels.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ml-platform
  labels:
    # Enforce restricted policy
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
    # Warn about violations
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/warn-version: latest
```

---

## Security Best Practices

### 1. Principle of Least Privilege

```yaml
# Минимальные права
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get"]
    resourceNames: ["specific-secret"]  # Только конкретный ресурс
```

### 2. Регулярная ротация секретов

```bash
# Обновление секретов в Vault
vault kv put ml-platform/bff jwt_secret="$(openssl rand -base64 64)"
```

### 3. Сканирование образов

```yaml
# В CI/CD
- name: Scan image
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: 'myimage:latest'
    severity: 'CRITICAL,HIGH'
    exit-code: '1'
```

### 4. Network segmentation

```yaml
# Каждый сервис имеет свою NetworkPolicy
# Трафик разрешён только для необходимых соединений
```

### 5. Audit logging

```bash
# Включение audit в Kubernetes
# /etc/kubernetes/audit-policy.yaml
```

### 6. Security Headers в приложении

```python
# FastAPI middleware
from fastapi.middleware.cors import CORSMiddleware
from starlette.middleware.httpsredirect import HTTPSRedirectMiddleware

app.add_middleware(HTTPSRedirectMiddleware)
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://ml-platform.example.com"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["*"],
)

# Security headers
@app.middleware("http")
async def add_security_headers(request, call_next):
    response = await call_next(request)
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["X-XSS-Protection"] = "1; mode=block"
    response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
    return response
```

---

## Чеклист безопасности

- [ ] HTTPS настроен через cert-manager
- [ ] JWT аутентификация реализована
- [ ] Секреты хранятся в Vault
- [ ] ServiceAccounts созданы для каждого сервиса
- [ ] RBAC настроен с минимальными правами
- [ ] Network Policies ограничивают трафик
- [ ] SecurityContext настроен для всех подов
- [ ] Образы сканируются на уязвимости
- [ ] Регулярная ротация секретов настроена

---

## Следующие шаги

Безопасность настроена! Теперь настроим Kafka:

➡️ [12. Kafka Setup](./12-kafka-setup.md)

