# 08. GitHub Actions CI/CD

## Содержание
- [Что такое CI/CD?](#что-такое-cicd)
- [GitHub Actions: основы](#github-actions-основы)
- [Структура workflow](#структура-workflow)
- [CI Pipeline: тестирование](#ci-pipeline-тестирование)
- [CD Pipeline: сборка и публикация](#cd-pipeline-сборка-и-публикация)
- [Secrets и переменные](#secrets-и-переменные)
- [Matrix builds](#matrix-builds)
- [Кэширование](#кэширование)
- [Полные примеры](#полные-примеры)
- [Best Practices](#best-practices)

---

## Что такое CI/CD?

### CI (Continuous Integration)

**Continuous Integration** — практика частой интеграции кода в общую ветку с автоматическим тестированием.

```
┌─────────────────────────────────────────────────────────────────────┐
│                     Continuous Integration                           │
│                                                                     │
│  Developer → Push → [Build] → [Lint] → [Test] → [Security Scan]    │
│                                            │                        │
│                                            ▼                        │
│                                    ✅ Merge allowed                  │
│                                    ❌ Merge blocked                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### CD (Continuous Deployment/Delivery)

**Continuous Deployment** — автоматический деплой каждого изменения в production.
**Continuous Delivery** — автоматическая подготовка к деплою, но ручное подтверждение.

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Continuous Deployment                             │
│                                                                     │
│  Merge to main → [Build Image] → [Push to Registry] → [Deploy]     │
│                                                            │        │
│                                                            ▼        │
│                                                    🚀 Production    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Наш CI/CD Pipeline

```
┌─────────────────────────────────────────────────────────────────────┐
│                       ML Platform CI/CD                              │
│                                                                     │
│  ┌─────────────┐     ┌─────────────────────────────────────┐       │
│  │ Pull Request│────▶│               CI                     │       │
│  └─────────────┘     │  • Lint (Python, TypeScript)        │       │
│                      │  • Type check                        │       │
│                      │  • Unit tests                        │       │
│                      │  • Security scan                     │       │
│                      └─────────────────────────────────────┘       │
│                                                                     │
│  ┌─────────────┐     ┌─────────────────────────────────────┐       │
│  │ Merge to    │────▶│               CD                     │       │
│  │ main        │     │  • Build Docker images               │       │
│  └─────────────┘     │  • Push to ghcr.io                  │       │
│                      │  • Update Helm values               │       │
│                      │  • ArgoCD syncs automatically       │       │
│                      └─────────────────────────────────────┘       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## GitHub Actions: основы

### Терминология

| Термин | Описание |
|--------|----------|
| **Workflow** | Автоматизированный процесс (YAML файл) |
| **Event** | Триггер, запускающий workflow (push, pull_request) |
| **Job** | Набор шагов, выполняемых на одном runner |
| **Step** | Отдельная задача внутри job |
| **Action** | Переиспользуемый компонент (actions/checkout) |
| **Runner** | Сервер, выполняющий workflow |

### Где хранятся workflows?

```
.github/
└── workflows/
    ├── ci.yml              # CI pipeline
    ├── build-frontend.yml  # Build & push frontend
    ├── build-bff.yml       # Build & push BFF
    ├── build-worker.yml    # Build & push worker
    └── release.yml         # Release workflow
```

---

## Структура workflow

### Минимальный workflow

```yaml
# .github/workflows/hello.yml
name: Hello World

on: push                    # Триггер

jobs:
  hello:                    # Имя job
    runs-on: ubuntu-latest  # Runner
    steps:
      - name: Say hello
        run: echo "Hello, World!"
```

### Полная структура

```yaml
name: CI/CD Pipeline

# Когда запускать
on:
  push:
    branches: [main, develop]
    paths:
      - 'services/**'
      - '.github/workflows/**'
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 0 * * *'     # Ежедневно в полночь
  workflow_dispatch:         # Ручной запуск
    inputs:
      environment:
        description: 'Environment to deploy'
        required: true
        default: 'staging'
        type: choice
        options:
          - staging
          - production

# Переменные окружения для всего workflow
env:
  REGISTRY: ghcr.io
  IMAGE_PREFIX: ${{ github.repository_owner }}/ml-platform

# Permissions
permissions:
  contents: read
  packages: write

# Jobs
jobs:
  test:
    name: Run Tests
    runs-on: ubuntu-latest
    
    # Сервисы (контейнеры)
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: pip install -r requirements.txt
      
      - name: Run tests
        env:
          DATABASE_URL: postgresql://postgres:test@localhost:5432/postgres
        run: pytest

  build:
    name: Build and Push
    runs-on: ubuntu-latest
    needs: test             # Зависимость от test job
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Build image
        run: docker build -t myimage .
```

---

## CI Pipeline: тестирование

### Полный CI workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main, develop]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  # ==========================================
  # Lint и проверка типов Python
  # ==========================================
  lint-python:
    name: Lint Python
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      - name: Cache pip
        uses: actions/cache@v4
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements*.txt') }}
          restore-keys: |
            ${{ runner.os }}-pip-
      
      - name: Install linters
        run: pip install ruff mypy
      
      - name: Run Ruff (linter)
        run: ruff check services/
      
      - name: Run Ruff (formatter check)
        run: ruff format --check services/
      
      - name: Run MyPy (type check)
        run: mypy services/bff services/train-worker services/artifact-service

  # ==========================================
  # Lint TypeScript/JavaScript
  # ==========================================
  lint-frontend:
    name: Lint Frontend
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: services/frontend
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: services/frontend/package-lock.json
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run ESLint
        run: npm run lint
      
      - name: Run TypeScript check
        run: npm run type-check
      
      - name: Run Prettier check
        run: npm run format:check

  # ==========================================
  # Тесты BFF
  # ==========================================
  test-bff:
    name: Test BFF
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: services/bff
    
    services:
      postgres:
        image: postgres:15-alpine
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      - name: Cache pip
        uses: actions/cache@v4
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip-bff-${{ hashFiles('services/bff/requirements*.txt') }}
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install -r requirements-dev.txt
      
      - name: Run tests
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/test
          JWT_SECRET_KEY: test-secret-key
          ENVIRONMENT: test
        run: pytest --cov=app --cov-report=xml
      
      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          files: ./services/bff/coverage.xml
          flags: bff

  # ==========================================
  # Тесты Train Worker
  # ==========================================
  test-train-worker:
    name: Test Train Worker
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: services/train-worker
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      - name: Cache pip
        uses: actions/cache@v4
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip-worker-${{ hashFiles('services/train-worker/requirements*.txt') }}
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install pytest pytest-cov
      
      - name: Run tests
        run: pytest --cov=app --cov-report=xml
      
      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          files: ./services/train-worker/coverage.xml
          flags: worker

  # ==========================================
  # Тесты Frontend
  # ==========================================
  test-frontend:
    name: Test Frontend
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: services/frontend
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: services/frontend/package-lock.json
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm run test -- --coverage
      
      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          files: ./services/frontend/coverage/lcov.info
          flags: frontend

  # ==========================================
  # Security Scan
  # ==========================================
  security-scan:
    name: Security Scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
      
      - name: Upload Trivy scan results
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: 'trivy-results.sarif'

  # ==========================================
  # Helm lint
  # ==========================================
  helm-lint:
    name: Helm Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Helm
        uses: azure/setup-helm@v4
      
      - name: Lint charts
        run: |
          for chart in helm/*/; do
            echo "Linting $chart"
            helm lint "$chart"
          done
```

---

## CD Pipeline: сборка и публикация

### Build и Push образов

```yaml
# .github/workflows/build.yml
name: Build and Push

on:
  push:
    branches: [main]
    paths:
      - 'services/**'
      - 'helm/**'
      - '.github/workflows/build.yml'

env:
  REGISTRY: ghcr.io
  IMAGE_PREFIX: ${{ github.repository_owner }}/ml-platform

permissions:
  contents: write
  packages: write

jobs:
  # ==========================================
  # Определение изменённых сервисов
  # ==========================================
  changes:
    name: Detect Changes
    runs-on: ubuntu-latest
    outputs:
      frontend: ${{ steps.filter.outputs.frontend }}
      bff: ${{ steps.filter.outputs.bff }}
      worker: ${{ steps.filter.outputs.worker }}
      artifact: ${{ steps.filter.outputs.artifact }}
    steps:
      - uses: actions/checkout@v4
      
      - uses: dorny/paths-filter@v3
        id: filter
        with:
          filters: |
            frontend:
              - 'services/frontend/**'
            bff:
              - 'services/bff/**'
            worker:
              - 'services/train-worker/**'
            artifact:
              - 'services/artifact-service/**'

  # ==========================================
  # Build Frontend
  # ==========================================
  build-frontend:
    name: Build Frontend
    runs-on: ubuntu-latest
    needs: changes
    if: needs.changes.outputs.frontend == 'true'
    outputs:
      image-tag: ${{ steps.meta.outputs.tags }}
      image-digest: ${{ steps.build.outputs.digest }}
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}-frontend
          tags: |
            type=sha,prefix=
            type=ref,event=branch
            type=raw,value=latest,enable={{is_default_branch}}
      
      - name: Build and push
        id: build
        uses: docker/build-push-action@v5
        with:
          context: services/frontend
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # ==========================================
  # Build BFF
  # ==========================================
  build-bff:
    name: Build BFF
    runs-on: ubuntu-latest
    needs: changes
    if: needs.changes.outputs.bff == 'true'
    outputs:
      image-tag: ${{ steps.meta.outputs.tags }}
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}-bff
          tags: |
            type=sha,prefix=
            type=ref,event=branch
            type=raw,value=latest,enable={{is_default_branch}}
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: services/bff
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # ==========================================
  # Build Train Worker
  # ==========================================
  build-worker:
    name: Build Train Worker
    runs-on: ubuntu-latest
    needs: changes
    if: needs.changes.outputs.worker == 'true'
    outputs:
      image-tag: ${{ steps.meta.outputs.tags }}
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}-train-worker
          tags: |
            type=sha,prefix=
            type=ref,event=branch
            type=raw,value=latest,enable={{is_default_branch}}
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: services/train-worker
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # ==========================================
  # Build Artifact Service
  # ==========================================
  build-artifact:
    name: Build Artifact Service
    runs-on: ubuntu-latest
    needs: changes
    if: needs.changes.outputs.artifact == 'true'
    outputs:
      image-tag: ${{ steps.meta.outputs.tags }}
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}-artifact-service
          tags: |
            type=sha,prefix=
            type=ref,event=branch
            type=raw,value=latest,enable={{is_default_branch}}
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: services/artifact-service
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # ==========================================
  # Update Helm values for ArgoCD
  # ==========================================
  update-helm:
    name: Update Helm Values
    runs-on: ubuntu-latest
    needs: [build-frontend, build-bff, build-worker, build-artifact]
    if: always() && !cancelled() && !failure()
    
    steps:
      - uses: actions/checkout@v4
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Get short SHA
        id: sha
        run: echo "short=$(git rev-parse --short HEAD)" >> $GITHUB_OUTPUT
      
      - name: Update frontend tag
        if: needs.build-frontend.result == 'success'
        run: |
          yq -i '.frontend.image.tag = "${{ steps.sha.outputs.short }}"' \
            helm/ml-platform/values.yaml
      
      - name: Update BFF tag
        if: needs.build-bff.result == 'success'
        run: |
          yq -i '.bff.image.tag = "${{ steps.sha.outputs.short }}"' \
            helm/ml-platform/values.yaml
      
      - name: Update worker tag
        if: needs.build-worker.result == 'success'
        run: |
          yq -i '.train-worker.image.tag = "${{ steps.sha.outputs.short }}"' \
            helm/ml-platform/values.yaml
      
      - name: Update artifact-service tag
        if: needs.build-artifact.result == 'success'
        run: |
          yq -i '.artifact-service.image.tag = "${{ steps.sha.outputs.short }}"' \
            helm/ml-platform/values.yaml
      
      - name: Commit and push
        run: |
          git config user.name "GitHub Actions"
          git config user.email "actions@github.com"
          git add helm/ml-platform/values.yaml
          git diff --staged --quiet || git commit -m "chore: update image tags to ${{ steps.sha.outputs.short }}"
          git push
```

---

## Secrets и переменные

### Настройка Secrets в GitHub

1. Перейдите в **Settings** → **Secrets and variables** → **Actions**
2. Нажмите **New repository secret**

### Необходимые secrets

| Secret | Описание |
|--------|----------|
| `GITHUB_TOKEN` | Автоматически доступен |
| `AWS_ACCESS_KEY_ID` | Для доступа к S3 (тесты) |
| `AWS_SECRET_ACCESS_KEY` | Для доступа к S3 (тесты) |
| `CODECOV_TOKEN` | Для загрузки coverage |

### Использование secrets

```yaml
steps:
  - name: Use secret
    env:
      API_KEY: ${{ secrets.API_KEY }}
    run: echo "Using API key"
  
  - name: Login to registry
    uses: docker/login-action@v3
    with:
      username: ${{ secrets.DOCKER_USERNAME }}
      password: ${{ secrets.DOCKER_PASSWORD }}
```

### Environment secrets

Для разных окружений (staging, production):

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production    # Использовать секреты из environment
    steps:
      - name: Deploy
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}  # Из production environment
```

---

## Matrix builds

Matrix позволяет запускать job с разными комбинациями параметров:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ['3.10', '3.11', '3.12']
        os: [ubuntu-latest, macos-latest]
      fail-fast: false    # Не останавливать другие при ошибке
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      
      - name: Run tests
        run: pytest
```

### Исключение комбинаций

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    python-version: ['3.10', '3.11']
    exclude:
      - os: windows-latest
        python-version: '3.10'
```

---

## Кэширование

### Кэширование pip

```yaml
- name: Cache pip
  uses: actions/cache@v4
  with:
    path: ~/.cache/pip
    key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
    restore-keys: |
      ${{ runner.os }}-pip-
```

### Кэширование npm

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'
    cache-dependency-path: services/frontend/package-lock.json
```

### Кэширование Docker layers

```yaml
- name: Build and push
  uses: docker/build-push-action@v5
  with:
    context: .
    push: true
    tags: myimage:latest
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

---

## Полные примеры

### Release workflow

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags:
      - 'v*'

permissions:
  contents: write
  packages: write

jobs:
  release:
    name: Create Release
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: Generate changelog
        id: changelog
        uses: mikepenz/release-changelog-builder-action@v4
        with:
          configuration: ".github/changelog-config.json"
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Create Release
        uses: softprops/action-gh-release@v1
        with:
          body: ${{ steps.changelog.outputs.changelog }}
          draft: false
          prerelease: ${{ contains(github.ref, 'rc') || contains(github.ref, 'beta') }}

  build-and-push:
    name: Build Release Images
    runs-on: ubuntu-latest
    needs: release
    strategy:
      matrix:
        service: [frontend, bff, train-worker, artifact-service]
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Get version from tag
        id: version
        run: echo "version=${GITHUB_REF#refs/tags/v}" >> $GITHUB_OUTPUT
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: services/${{ matrix.service }}
          push: true
          tags: |
            ghcr.io/${{ github.repository_owner }}/ml-platform-${{ matrix.service }}:${{ steps.version.outputs.version }}
            ghcr.io/${{ github.repository_owner }}/ml-platform-${{ matrix.service }}:latest
```

### Scheduled workflow

```yaml
# .github/workflows/security-scan.yml
name: Scheduled Security Scan

on:
  schedule:
    - cron: '0 6 * * 1'  # Каждый понедельник в 6:00 UTC
  workflow_dispatch:

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          severity: 'CRITICAL,HIGH,MEDIUM'
          format: 'table'
```

---

## Best Practices

### 1. Используйте версионированные actions

```yaml
# Хорошо
uses: actions/checkout@v4

# Плохо
uses: actions/checkout@main
```

### 2. Минимизируйте права

```yaml
permissions:
  contents: read    # Только чтение
  packages: write   # Только для публикации образов
```

### 3. Используйте concurrency

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

### 4. Условное выполнение

```yaml
# Только при изменении определённых файлов
- uses: dorny/paths-filter@v3
  id: filter
  with:
    filters: |
      backend:
        - 'services/bff/**'

- name: Build BFF
  if: steps.filter.outputs.backend == 'true'
```

### 5. Reusable workflows

```yaml
# .github/workflows/reusable-build.yml
name: Reusable Build

on:
  workflow_call:
    inputs:
      service:
        required: true
        type: string

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build ${{ inputs.service }}
        run: docker build -t ${{ inputs.service }} ./services/${{ inputs.service }}
```

```yaml
# .github/workflows/build-all.yml
jobs:
  build-frontend:
    uses: ./.github/workflows/reusable-build.yml
    with:
      service: frontend
  
  build-bff:
    uses: ./.github/workflows/reusable-build.yml
    with:
      service: bff
```

---

## Следующие шаги

CI/CD настроен! Теперь настроим GitOps с ArgoCD для автоматического деплоя:

➡️ [09. ArgoCD GitOps](./09-argocd-gitops.md)

---

## Чеклист

- [ ] Создан CI workflow (lint, tests, security scan)
- [ ] Создан Build workflow для всех сервисов
- [ ] Настроены GitHub Secrets
- [ ] Настроено кэширование для pip и npm
- [ ] Настроен Docker layer caching
- [ ] Workflow обновляет Helm values после сборки
- [ ] Настроен Release workflow
- [ ] Workflows проходят успешно

