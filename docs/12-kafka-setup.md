# 12. Apache Kafka

## Содержание
- [Что такое Apache Kafka?](#что-такое-apache-kafka)
- [Основные концепции](#основные-концепции)
- [Развёртывание в Kubernetes](#развёртывание-в-kubernetes)
- [Настройка топиков](#настройка-топиков)
- [Интеграция с Python](#интеграция-с-python)
- [Producer (BFF)](#producer-bff)
- [Consumer (Train Worker)](#consumer-train-worker)
- [Мониторинг Kafka](#мониторинг-kafka)
- [Best Practices](#best-practices)

---

## Что такое Apache Kafka?

**Apache Kafka** — распределённая платформа потоковой обработки событий.

### Зачем нужен Kafka в нашем проекте?

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Без Kafka (синхронно)                            │
│                                                                     │
│  User ──▶ BFF ──▶ Training ──▶ Response                            │
│           │         │                                               │
│           │    ⏱️ 5-30 минут                                        │
│           │         │                                               │
│           └─────────┘                                               │
│                                                                     │
│  Проблемы:                                                          │
│  • HTTP timeout                                                     │
│  • BFF заблокирован                                                 │
│  • Если worker упал — потеря задачи                                │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                    С Kafka (асинхронно)                             │
│                                                                     │
│  User ──▶ BFF ──▶ Kafka ──▶ Worker ──▶ S3                          │
│           │         │          │                                    │
│           │   мгновенно        │                                    │
│           └─────────┘     ⏱️ 5-30 минут                             │
│           Response: "Task queued"                                   │
│                                                                     │
│  Преимущества:                                                      │
│  • BFF отвечает мгновенно                                          │
│  • Задачи не теряются                                              │
│  • Можно масштабировать workers                                    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Основные концепции

### Архитектура Kafka

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Kafka Cluster                                 │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐ │
│  │                         Topic: training-tasks                  │ │
│  │  ┌─────────────────────────────────────────────────────────┐  │ │
│  │  │ Partition 0: [msg1] [msg2] [msg3] [msg4]              │  │ │
│  │  └─────────────────────────────────────────────────────────┘  │ │
│  │  ┌─────────────────────────────────────────────────────────┐  │ │
│  │  │ Partition 1: [msg5] [msg6] [msg7]                      │  │ │
│  │  └─────────────────────────────────────────────────────────┘  │ │
│  │  ┌─────────────────────────────────────────────────────────┐  │ │
│  │  │ Partition 2: [msg8] [msg9]                             │  │ │
│  │  └─────────────────────────────────────────────────────────┘  │ │
│  └───────────────────────────────────────────────────────────────┘ │
│                                                                     │
│  Producers                          Consumers                       │
│  ┌─────┐                           ┌─────────────────────────────┐ │
│  │ BFF │──────▶ Topic ──────▶      │  Consumer Group: workers   │ │
│  └─────┘                           │  ┌────────┐ ┌────────┐     │ │
│                                    │  │Worker 1│ │Worker 2│     │ │
│                                    │  │ Part 0 │ │ Part 1,2│    │ │
│                                    │  └────────┘ └────────┘     │ │
│                                    └─────────────────────────────┘ │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Термины

| Термин | Описание |
|--------|----------|
| **Broker** | Сервер Kafka |
| **Topic** | Категория сообщений (как таблица в БД) |
| **Partition** | Раздел топика (для параллелизма) |
| **Producer** | Отправитель сообщений |
| **Consumer** | Получатель сообщений |
| **Consumer Group** | Группа consumers, читающих один топик |
| **Offset** | Позиция сообщения в партиции |
| **Replication** | Копирование данных на другие брокеры |

### Гарантии доставки

| Уровень | Описание |
|---------|----------|
| `at-most-once` | Максимум один раз (возможна потеря) |
| `at-least-once` | Минимум один раз (возможны дубликаты) |
| `exactly-once` | Ровно один раз (сложнее всего) |

---

## Развёртывание в Kubernetes

### Через Helm (Bitnami)

```bash
# Добавление репозитория
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Установка
helm install kafka bitnami/kafka \
  --namespace ml-platform \
  --set replicaCount=3 \
  --set persistence.enabled=true \
  --set persistence.size=10Gi
```

### Кастомные values

```yaml
# helm/kafka-values.yaml
replicaCount: 3

persistence:
  enabled: true
  size: 20Gi
  storageClass: "standard"

# Настройки Kafka
extraConfig: |
  auto.create.topics.enable=false
  default.replication.factor=3
  min.insync.replicas=2
  num.partitions=6

# Ресурсы
resources:
  requests:
    cpu: 250m
    memory: 512Mi
  limits:
    cpu: 1000m
    memory: 2Gi

# Metrics для Prometheus
metrics:
  kafka:
    enabled: true
  jmx:
    enabled: true

# Zookeeper (или KRaft в новых версиях)
zookeeper:
  enabled: true
  replicaCount: 3
  persistence:
    enabled: true
    size: 8Gi
```

```bash
helm install kafka bitnami/kafka \
  --namespace ml-platform \
  -f helm/kafka-values.yaml
```

### Strimzi Operator (альтернатива)

```bash
# Установка Strimzi Operator
kubectl create namespace kafka
kubectl apply -f 'https://strimzi.io/install/latest?namespace=kafka'
```

```yaml
# kafka-cluster.yaml
apiVersion: kafka.strimzi.io/v1beta2
kind: Kafka
metadata:
  name: ml-platform-kafka
  namespace: ml-platform
spec:
  kafka:
    version: 3.6.0
    replicas: 3
    listeners:
      - name: plain
        port: 9092
        type: internal
        tls: false
      - name: tls
        port: 9093
        type: internal
        tls: true
    config:
      auto.create.topics.enable: "false"
      offsets.topic.replication.factor: 3
      transaction.state.log.replication.factor: 3
      transaction.state.log.min.isr: 2
      default.replication.factor: 3
      min.insync.replicas: 2
    storage:
      type: persistent-claim
      size: 20Gi
  zookeeper:
    replicas: 3
    storage:
      type: persistent-claim
      size: 10Gi
  entityOperator:
    topicOperator: {}
    userOperator: {}
```

---

## Настройка топиков

### Создание топика через CLI

```bash
# Подключение к поду Kafka
kubectl exec -it kafka-0 -n ml-platform -- /bin/bash

# Создание топика
kafka-topics.sh --create \
  --topic training-tasks \
  --bootstrap-server localhost:9092 \
  --partitions 6 \
  --replication-factor 3

# Список топиков
kafka-topics.sh --list --bootstrap-server localhost:9092

# Информация о топике
kafka-topics.sh --describe \
  --topic training-tasks \
  --bootstrap-server localhost:9092
```

### Через Strimzi KafkaTopic

```yaml
# k8s/kafka/training-tasks-topic.yaml
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaTopic
metadata:
  name: training-tasks
  namespace: ml-platform
  labels:
    strimzi.io/cluster: ml-platform-kafka
spec:
  partitions: 6
  replicas: 3
  config:
    retention.ms: 604800000      # 7 дней
    cleanup.policy: delete
    max.message.bytes: 10485760  # 10 MB

---
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaTopic
metadata:
  name: training-results
  namespace: ml-platform
  labels:
    strimzi.io/cluster: ml-platform-kafka
spec:
  partitions: 6
  replicas: 3
  config:
    retention.ms: 2592000000     # 30 дней
```

### Рекомендации по партициям

```
Партиции = max(Throughput / Partition_Throughput, Consumers)

Для нашего проекта:
- Ожидаемая нагрузка: ~100 задач/час
- Количество workers: 2-10
- Рекомендуемое количество партиций: 6
```

---

## Интеграция с Python

### Библиотеки

| Библиотека | Описание |
|------------|----------|
| `confluent-kafka` | Официальный клиент (рекомендуется) |
| `kafka-python` | Чистый Python клиент |
| `aiokafka` | Асинхронный клиент |

### Установка

```bash
pip install confluent-kafka
# или для async
pip install aiokafka
```

### Схема сообщений

```python
# app/schemas/kafka.py
from pydantic import BaseModel
from typing import Optional, Dict, Any
from uuid import UUID
from datetime import datetime


class TrainingTaskMessage(BaseModel):
    """Сообщение с задачей на обучение"""
    experiment_id: UUID
    user_id: UUID
    dataset_id: UUID
    dataset_s3_path: str
    model_type: str
    hyperparameters: Dict[str, Any]
    created_at: datetime
    
    class Config:
        json_encoders = {
            UUID: str,
            datetime: lambda v: v.isoformat()
        }


class TrainingResultMessage(BaseModel):
    """Сообщение с результатом обучения"""
    experiment_id: UUID
    status: str  # "completed", "failed"
    metrics: Optional[Dict[str, float]] = None
    model_s3_path: Optional[str] = None
    report_s3_path: Optional[str] = None
    error_message: Optional[str] = None
    training_duration_seconds: float
    completed_at: datetime
```

---

## Producer (BFF)

### Конфигурация Producer

```python
# app/services/kafka_producer.py
import json
from confluent_kafka import Producer
from app.core.config import settings
from app.schemas.kafka import TrainingTaskMessage
import structlog

logger = structlog.get_logger()


class KafkaProducer:
    def __init__(self):
        self.config = {
            'bootstrap.servers': settings.KAFKA_BOOTSTRAP_SERVERS,
            'client.id': 'bff-producer',
            # Гарантия доставки
            'acks': 'all',              # Ждать подтверждения от всех реплик
            'retries': 3,               # Количество повторов
            'retry.backoff.ms': 1000,   # Задержка между повторами
            # Производительность
            'batch.size': 16384,        # Размер батча
            'linger.ms': 10,            # Ожидание для формирования батча
            'compression.type': 'snappy',
        }
        self.producer = Producer(self.config)
    
    def delivery_callback(self, err, msg):
        """Callback при доставке сообщения"""
        if err:
            logger.error("Message delivery failed", error=str(err))
        else:
            logger.info(
                "Message delivered",
                topic=msg.topic(),
                partition=msg.partition(),
                offset=msg.offset()
            )
    
    def send_training_task(self, task: TrainingTaskMessage):
        """Отправка задачи на обучение"""
        try:
            # Сериализация
            message = task.json()
            
            # Отправка
            self.producer.produce(
                topic='training-tasks',
                key=str(task.experiment_id).encode('utf-8'),
                value=message.encode('utf-8'),
                callback=self.delivery_callback
            )
            
            # Принудительная отправка
            self.producer.flush()
            
            logger.info("Training task sent", experiment_id=str(task.experiment_id))
            
        except Exception as e:
            logger.error("Failed to send training task", error=str(e))
            raise
    
    def close(self):
        """Закрытие producer"""
        self.producer.flush()


# Singleton
kafka_producer = KafkaProducer()
```

### Использование в API

```python
# app/api/experiments.py
from fastapi import APIRouter, Depends, HTTPException
from app.services.kafka_producer import kafka_producer
from app.schemas.kafka import TrainingTaskMessage
from app.api.deps import get_current_user
from datetime import datetime
import uuid

router = APIRouter()


@router.post("/experiments")
async def create_experiment(
    request: CreateExperimentRequest,
    current_user = Depends(get_current_user),
    db = Depends(get_db)
):
    """Создание нового эксперимента"""
    
    # Создание записи в БД
    experiment = Experiment(
        id=uuid.uuid4(),
        user_id=current_user.id,
        dataset_id=request.dataset_id,
        model_type=request.model_type,
        hyperparameters=request.hyperparameters,
        status="pending"
    )
    db.add(experiment)
    await db.commit()
    
    # Получение информации о датасете
    dataset = await db.get(Dataset, request.dataset_id)
    
    # Отправка задачи в Kafka
    task = TrainingTaskMessage(
        experiment_id=experiment.id,
        user_id=current_user.id,
        dataset_id=dataset.id,
        dataset_s3_path=dataset.s3_path,
        model_type=request.model_type,
        hyperparameters=request.hyperparameters,
        created_at=datetime.utcnow()
    )
    
    kafka_producer.send_training_task(task)
    
    return {
        "experiment_id": str(experiment.id),
        "status": "pending",
        "message": "Training task queued"
    }
```

---

## Consumer (Train Worker)

### Конфигурация Consumer

```python
# app/main.py (train-worker)
import json
import signal
from confluent_kafka import Consumer, KafkaError
from app.core.config import settings
from app.schemas.kafka import TrainingTaskMessage
from app.training.trainer import ModelTrainer
import structlog

logger = structlog.get_logger()


class TrainingWorker:
    def __init__(self):
        self.config = {
            'bootstrap.servers': settings.KAFKA_BOOTSTRAP_SERVERS,
            'group.id': settings.KAFKA_GROUP_ID,
            'client.id': f'train-worker-{settings.WORKER_ID}',
            # Offset management
            'auto.offset.reset': 'earliest',  # Читать с начала если нет offset
            'enable.auto.commit': False,       # Ручной commit
            # Consumer settings
            'max.poll.interval.ms': 3600000,  # 1 час на обработку
            'session.timeout.ms': 30000,
            'heartbeat.interval.ms': 10000,
        }
        self.consumer = Consumer(self.config)
        self.trainer = ModelTrainer()
        self.running = True
        
        # Graceful shutdown
        signal.signal(signal.SIGTERM, self.shutdown)
        signal.signal(signal.SIGINT, self.shutdown)
    
    def shutdown(self, signum, frame):
        """Graceful shutdown"""
        logger.info("Shutting down worker...")
        self.running = False
    
    def process_message(self, message: TrainingTaskMessage):
        """Обработка одного сообщения"""
        logger.info(
            "Processing training task",
            experiment_id=str(message.experiment_id)
        )
        
        try:
            # Обучение модели
            result = self.trainer.train(
                dataset_s3_path=message.dataset_s3_path,
                model_type=message.model_type,
                hyperparameters=message.hyperparameters,
                experiment_id=message.experiment_id
            )
            
            logger.info(
                "Training completed",
                experiment_id=str(message.experiment_id),
                metrics=result.metrics
            )
            
            return result
            
        except Exception as e:
            logger.error(
                "Training failed",
                experiment_id=str(message.experiment_id),
                error=str(e)
            )
            raise
    
    def run(self):
        """Основной цикл worker"""
        self.consumer.subscribe(['training-tasks'])
        logger.info("Worker started, waiting for tasks...")
        
        # Создаём health file
        with open('/tmp/worker_healthy', 'w') as f:
            f.write('healthy')
        
        while self.running:
            try:
                # Poll с таймаутом
                msg = self.consumer.poll(timeout=1.0)
                
                if msg is None:
                    continue
                
                if msg.error():
                    if msg.error().code() == KafkaError._PARTITION_EOF:
                        continue
                    else:
                        logger.error("Kafka error", error=msg.error())
                        continue
                
                # Десериализация
                task = TrainingTaskMessage.parse_raw(msg.value().decode('utf-8'))
                
                # Обработка
                self.process_message(task)
                
                # Commit offset после успешной обработки
                self.consumer.commit(asynchronous=False)
                
            except Exception as e:
                logger.error("Error processing message", error=str(e))
                # Не делаем commit — сообщение будет повторно обработано
        
        # Cleanup
        self.consumer.close()
        logger.info("Worker stopped")


if __name__ == "__main__":
    worker = TrainingWorker()
    worker.run()
```

### Async версия (aiokafka)

```python
# app/main.py (async version)
import asyncio
from aiokafka import AIOKafkaConsumer
from app.schemas.kafka import TrainingTaskMessage
from app.training.trainer import ModelTrainer
import structlog

logger = structlog.get_logger()


async def main():
    consumer = AIOKafkaConsumer(
        'training-tasks',
        bootstrap_servers='kafka:9092',
        group_id='train-workers',
        auto_offset_reset='earliest',
        enable_auto_commit=False,
    )
    
    trainer = ModelTrainer()
    
    await consumer.start()
    logger.info("Worker started")
    
    try:
        async for msg in consumer:
            task = TrainingTaskMessage.parse_raw(msg.value.decode('utf-8'))
            
            logger.info("Processing task", experiment_id=str(task.experiment_id))
            
            try:
                await trainer.train_async(task)
                await consumer.commit()
            except Exception as e:
                logger.error("Training failed", error=str(e))
    finally:
        await consumer.stop()


if __name__ == "__main__":
    asyncio.run(main())
```

---

## Мониторинг Kafka

### Kafka UI

```yaml
# docker-compose.yml или Helm
kafka-ui:
  image: provectuslabs/kafka-ui:latest
  ports:
    - "8080:8080"
  environment:
    KAFKA_CLUSTERS_0_NAME: ml-platform
    KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
```

### Метрики для Prometheus

```yaml
# Bitnami Kafka с метриками
metrics:
  kafka:
    enabled: true
    containerPort: 9308
    serviceMonitor:
      enabled: true
      namespace: monitoring
```

### Важные метрики

| Метрика | Описание | Alert threshold |
|---------|----------|----------------|
| `kafka_consumer_lag` | Отставание consumer | > 1000 |
| `kafka_server_replicamanager_underreplicatedpartitions` | Недореплицированные партиции | > 0 |
| `kafka_controller_offlinepartitionscount` | Офлайн партиции | > 0 |
| `kafka_network_requestmetrics_requestspersec` | Запросов в секунду | Зависит от нагрузки |

### Grafana Dashboard

```json
{
  "title": "Kafka Overview",
  "panels": [
    {
      "title": "Consumer Lag",
      "type": "graph",
      "targets": [
        {
          "expr": "sum(kafka_consumergroup_lag) by (consumergroup, topic)"
        }
      ]
    },
    {
      "title": "Messages Per Second",
      "type": "graph",
      "targets": [
        {
          "expr": "sum(rate(kafka_server_brokertopicmetrics_messagesinpersec[5m])) by (topic)"
        }
      ]
    }
  ]
}
```

---

## Best Practices

### 1. Правильный выбор key

```python
# Key определяет партицию
# Сообщения с одинаковым key попадут в одну партицию

# Хорошо: experiment_id как key (порядок сохраняется для одного эксперимента)
producer.produce(
    topic='training-tasks',
    key=str(experiment_id).encode('utf-8'),
    value=message
)
```

### 2. Идемпотентность consumer

```python
# Обработка должна быть идемпотентной (повторное выполнение безопасно)
def process_message(self, task):
    # Проверяем, не обработали ли уже
    existing = db.query(Result).filter(
        Result.experiment_id == task.experiment_id
    ).first()
    
    if existing:
        logger.info("Already processed, skipping")
        return
    
    # Обработка...
```

### 3. Dead Letter Queue (DLQ)

```python
# Сообщения с ошибками отправляем в DLQ
try:
    process_message(task)
except Exception as e:
    producer.produce(
        topic='training-tasks-dlq',
        key=msg.key(),
        value=msg.value(),
        headers={'error': str(e)}
    )
```

### 4. Graceful shutdown

```python
# Worker должен корректно завершаться
signal.signal(signal.SIGTERM, shutdown_handler)

def shutdown_handler(signum, frame):
    consumer.close()  # Commit offsets, leave group
```

### 5. Правильные настройки retention

```yaml
# Не хранить сообщения вечно
config:
  retention.ms: 604800000  # 7 дней
  retention.bytes: 1073741824  # 1 GB на партицию
```

---

## Следующие шаги

Kafka настроен! Теперь настроим мониторинг:

➡️ [13. Monitoring: Prometheus + Grafana](./13-monitoring-prometheus-grafana.md)

---

## Чеклист

- [ ] Kafka развёрнут в кластере (3 брокера)
- [ ] Созданы топики (training-tasks)
- [ ] BFF отправляет сообщения в Kafka
- [ ] Train Worker потребляет сообщения
- [ ] Настроен manual commit для надёжности
- [ ] Kafka UI доступен для мониторинга
- [ ] Метрики экспортируются в Prometheus
- [ ] Настроены алерты на consumer lag

