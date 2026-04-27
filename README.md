<p align="center">

![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/Message%20Broker-RabbitMQ-FF6600?logo=rabbitmq&logoColor=white)
![Python](https://img.shields.io/badge/Language-Python-3776AB?logo=python&logoColor=white)
![DevOps](https://img.shields.io/badge/DevOps-Automation-green)
![Observability](https://img.shields.io/badge/Observability-Monitoring-purple)
![Architecture](https://img.shields.io/badge/Architecture-Distributed-blue)

</p>

# 🐇 Kubernetes + RabbitMQ Messaging System

Arquitectura distribuida basada en eventos utilizando Kubernetes y RabbitMQ para procesamiento asincrónico con Producer y Consumer.

---

# 🏗 Arquitectura

<p align="center">
  <img src="architecturekbs.png" alt="Kubernetes RabbitMQ Architecture" width="1000"/>
</p>
---

# 🚀 Objetivo

Implementar un sistema de mensajería asincrónica en Kubernetes que permita:

- Envío de mensajes (Producer)
- Persistencia en cola (RabbitMQ)
- Consumo y procesamiento (Consumer)
- Escalado horizontal

---

# ⚙️ Componentes

## 🐇 RabbitMQ
- Broker de mensajería
- Cola persistente (`durable`)
- Comunicación interna vía DNS de Kubernetes

## 📤 Producer (Job)
- Envía mensajes a RabbitMQ
- Uso de Python + pika
- Ejecución puntual

## 📥 Consumer (Deployment)
- Escucha mensajes continuamente
- Procesamiento en tiempo real
- Escalable horizontalmente

---

# 🔧 Implementación Paso a Paso

## 1️⃣ Crear namespace

```bash
kubectl create namespace messaging
```

---

## 2️⃣ Desplegar RabbitMQ

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rabbitmq
  namespace: messaging
spec:
  replicas: 1
  selector:
    matchLabels:
      app: rabbitmq
  template:
    metadata:
      labels:
        app: rabbitmq
    spec:
      containers:
      - name: rabbitmq
        image: rabbitmq:3-management
        ports:
        - containerPort: 5672
        - containerPort: 15672
---
apiVersion: v1
kind: Service
metadata:
  name: rabbitmq
  namespace: messaging
spec:
  selector:
    app: rabbitmq
  ports:
  - name: amqp
    port: 5672
  - name: ui
    port: 15672
  type: NodePort
```

---

## 3️⃣ Crear Producer

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: producer
  namespace: messaging
spec:
  template:
    spec:
      containers:
      - name: producer
        image: python:3.9
        command: ["sh", "-c"]
        args:
        - |
          pip install pika && python -c "
import pika

connection = pika.BlockingConnection(
    pika.ConnectionParameters('rabbitmq.messaging.svc.cluster.local')
)
channel = connection.channel()

channel.queue_declare(queue='test-queue', durable=True)

channel.basic_publish(
    exchange='',
    routing_key='test-queue',
    body='Hola desde Kubernetes 🚀',
    properties=pika.BasicProperties(delivery_mode=2)
)

print('Mensaje enviado')

connection.close()
"
      restartPolicy: Never
```

---

## 4️⃣ Crear Consumer (ConfigMap + Deployment)

### ConfigMap

```bash
kubectl create configmap consumer-script \
  --from-file=consumer.py \
  -n messaging
```

### consumer.py

```python
import pika

print("Iniciando consumer...", flush=True)

connection = pika.BlockingConnection(
    pika.ConnectionParameters('rabbitmq.messaging.svc.cluster.local')
)
channel = connection.channel()

channel.queue_declare(queue='test-queue', durable=True)

def callback(ch, method, properties, body):
    print("Mensaje recibido:", body.decode(), flush=True)

channel.basic_consume(
    queue='test-queue',
    on_message_callback=callback,
    auto_ack=True
)

print("Esperando mensajes...", flush=True)
channel.start_consuming()
```

### Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: consumer
  namespace: messaging
spec:
  replicas: 1
  selector:
    matchLabels:
      app: consumer
  template:
    metadata:
      labels:
        app: consumer
    spec:
      containers:
      - name: consumer
        image: python:3.9
        command: ["sh", "-c"]
        args:
        - pip install pika && python /app/consumer.py
        volumeMounts:
        - name: script
          mountPath: /app
      volumes:
      - name: script
        configMap:
          name: consumer-script
```

---

# 🔍 Verificación

## Logs Consumer

```bash
kubectl logs -n messaging -l app=consumer -f
```

Salida esperada:

```
Iniciando consumer...
Esperando mensajes...
Mensaje recibido: Hola desde Kubernetes 🚀
```

---

## Ejecutar Producer

```bash
kubectl delete job producer -n messaging
kubectl apply -f producer.yaml
```

---

# 📈 Escalado

```bash
kubectl scale deployment consumer --replicas=3 -n messaging
```

✔ Procesamiento paralelo  
✔ Arquitectura distribuida real  

---

# 🔐 Buenas Prácticas

- Usar colas `durable=True`
- Mensajes persistentes (`delivery_mode=2`)
- Separar código con ConfigMap
- No usar `pip install` en producción
- Usar imágenes Docker personalizadas

---

# 🎯 Resultado

✔ Sistema asincrónico funcionando  
✔ Kubernetes operativo  
✔ Message broker integrado  
✔ Escalado horizontal  
✔ Arquitectura cloud-native  

---

# 📫 Autor

Jonas Carrillo Carballo  
Cloud Infrastructure & SRE Engineer  

