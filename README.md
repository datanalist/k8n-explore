# k8n-explore
Изучаем что такое Kubernetes и как его есть с Cursor

## 📚 Документация проекта

Полная документация проекта **ML Experiments Platform** находится в папке [`docs/`](./docs/).

### Структура документации

#### 🎯 Основы и начало работы

1. **[Обзор проекта](./docs/01-project-overview.md)**
   - Введение в ML Experiments Platform
   - Микросервисная архитектура и её преимущества
   - Описание всех компонентов системы
   - Технологический стек
   - Поток данных и взаимодействие сервисов

2. **[Структура репозитория](./docs/02-repository-structure.md)**
   - Организация монорепозитория
   - Детальное описание всех директорий
   - Соглашения об именовании
   - Структура каждого микросервиса

#### 🐳 Контейнеризация

3. **[Docker и контейнеризация](./docs/03-docker-basics.md)**
   - Основы Docker и зачем он нужен
   - Dockerfile для каждого сервиса
   - Многоэтапная сборка (multi-stage builds)
   - Оптимизация Docker-образов
   - Работа с Docker Registry (ghcr.io)

4. **[Docker Compose для локальной разработки](./docs/04-docker-compose-local.md)**
   - Настройка локального окружения
   - Docker Compose конфигурация
   - Сети и volumes
   - Hot-reload для разработки
   - Troubleshooting

#### ☸️ Kubernetes

5. **[Основы Kubernetes](./docs/05-kubernetes-basics.md)**
   - Архитектура Kubernetes
   - Основные объекты: Pod, Deployment, Service, Ingress
   - kubectl: работа с кластером
   - YAML-манифесты
   - Практический деплой сервисов

6. **[Helm Charts](./docs/06-helm-charts.md)**
   - Что такое Helm и зачем он нужен
   - Создание Helm-чартов для всех сервисов
   - Шаблоны и values
   - Umbrella Chart для всей платформы
   - Best Practices

7. **[Kubernetes Configs: ConfigMaps, HPA, Probes](./docs/07-kubernetes-configs.md)**
   - ConfigMap и Secrets
   - Resource Limits (CPU, память)
   - Liveness и Readiness Probes
   - Horizontal Pod Autoscaler (HPA)
   - Pod Disruption Budget
   - Network Policies

#### 🔄 CI/CD и GitOps

8. **[GitHub Actions CI/CD](./docs/08-github-actions-cicd.md)**
   - Настройка CI pipeline (тесты, линтинг)
   - Автоматическая сборка и публикация образов
   - Обновление Helm values
   - Matrix builds и кэширование
   - Best Practices

9. **[ArgoCD и GitOps](./docs/09-argocd-gitops.md)**
   - Принципы GitOps
   - Установка и настройка ArgoCD
   - App of Apps паттерн
   - Sync политики и hooks
   - Rollback и история деплоев

#### 🔒 Безопасность

10. **[HashiCorp Vault для управления секретами](./docs/10-vault-secrets.md)**
    - Проблема управления секретами
    - Установка и настройка Vault
    - Интеграция с Kubernetes
    - External Secrets Operator
    - Политики доступа и аудит

11. **[Безопасность: HTTPS, JWT, RBAC](./docs/11-security-https-jwt.md)**
    - Настройка HTTPS через Cert-Manager
    - JWT аутентификация в FastAPI
    - Kubernetes RBAC
    - Network Policies
    - Pod Security Standards

#### 🚀 Инфраструктура

12. **[Apache Kafka](./docs/12-kafka-setup.md)**
    - Зачем нужен Kafka для ML платформы
    - Основные концепции (Topics, Partitions, Consumer Groups)
    - Развёртывание в Kubernetes
    - Producer (BFF) и Consumer (Train Worker)
    - Мониторинг Kafka

13. **[Мониторинг: Prometheus + Grafana](./docs/13-monitoring-prometheus-grafana.md)**
    - Установка kube-prometheus-stack
    - Метрики приложения (FastAPI + prometheus_client)
    - Создание дашбордов в Grafana
    - Настройка алертов (PrometheusRule)
    - Логирование через Loki

14. **[Chaos Engineering с Chaos Mesh](./docs/14-chaos-engineering.md)**
    - Что такое Chaos Engineering и зачем он нужен
    - Установка Chaos Mesh
    - Типы экспериментов (PodChaos, NetworkChaos, StressChaos)
    - Проведение экспериментов для ML Platform
    - Анализ результатов и отчёты

#### 📋 Финальная документация

15. **[Финальная документация и инструкция по запуску](./docs/15-final-documentation.md)**
    - Полное описание проекта
    - Пошаговая инструкция по развёртыванию
    - Использование платформы (API endpoints)
    - Покрытие требований курса
    - Troubleshooting

---

## 🎯 Покрытие требований курса

| Требование | Реализация |
|------------|------------|
| ✅ Несколько микросервисов (≥3) | Frontend, BFF, Train Worker, Artifact Service |
| ✅ Развёртывание через Helm | Helm charts + umbrella chart |
| ✅ GitOps (ArgoCD) | ArgoCD с App of Apps pattern |
| ✅ CI/CD pipeline | GitHub Actions |
| ✅ Секреты через Vault | HashiCorp Vault + External Secrets |
| ✅ Безопасность | HTTPS, JWT, RBAC, Network Policies |
| ✅ HPA + Probes | Автомасштабирование и health checks |
| ✅ Chaos Engineering | Chaos Mesh эксперименты |
| ✅ Pub/Sub | Apache Kafka |
| ✅ Мониторинг | Prometheus + Grafana |
| ✅ Документация | 15 подробных документов |

---

## 🚀 Быстрый старт

### Локальная разработка

```bash
# Клонирование репозитория
git clone https://github.com/your-username/k8n-explore.git
cd k8n-explore

# Копирование переменных окружения
cp .env.example .env

# Запуск через Docker Compose
docker-compose up -d

# Открыть в браузере
# http://localhost:3000 - Frontend
# http://localhost:8000/docs - BFF API
```

### Развёртывание в Kubernetes

```bash
# Подключение к кластеру
kubectl config use-context your-cluster

# Установка через Helm
helm upgrade --install ml-platform ./helm/ml-platform \
  --namespace ml-platform \
  --create-namespace

# Проверка
kubectl get pods -n ml-platform
```

Подробные инструкции смотрите в [финальной документации](./docs/15-final-documentation.md).

---

## 📖 Как использовать документацию

1. **Начните с [обзора проекта](./docs/01-project-overview.md)** — поймёте архитектуру и компоненты
2. **Изучите [структуру репозитория](./docs/02-repository-structure.md)** — разберётесь где что находится
3. **Следуйте документам по порядку** — каждый документ строится на предыдущем
4. **Используйте [финальную документацию](./docs/15-final-documentation.md)** — как справочник для развёртывания

---

## 🛠 Технологический стек

- **Frontend:** React, TypeScript, Vite
- **Backend:** Python, FastAPI
- **ML:** scikit-learn, pandas
- **Database:** PostgreSQL
- **Message Broker:** Apache Kafka
- **Storage:** AWS S3
- **Orchestration:** Kubernetes, Helm
- **CI/CD:** GitHub Actions
- **GitOps:** ArgoCD
- **Secrets:** HashiCorp Vault
- **Monitoring:** Prometheus, Grafana, Loki
- **Chaos Engineering:** Chaos Mesh

---

## 📝 Лицензия

MIT