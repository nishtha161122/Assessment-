# Flask + MongoDB Kubernetes Deployment

## Overview
This project deploys a Python Flask application connected to a MongoDB database on a Kubernetes cluster using Minikube. The setup includes containerization, authentication, persistent storage, autoscaling, DNS-based service discovery, and resource management.

---

## Application Description

### Flask Application Endpoints
- **GET /**  
  Returns a welcome message with the current server time.

- **POST /data**  
  Inserts JSON data into MongoDB.

- **GET /data**  
  Retrieves all stored records from MongoDB.

The Flask application is deployed with **a minimum of 2 replicas**.

---

## Prerequisites
- Docker
- Minikube
- kubectl
- Python 3.x
- Docker Hub account (optional)

---

## Docker Image Setup

### Dockerfile
The Flask application is containerized using a Dockerfile.

### Build Docker Image
```bash
docker build -t <docker-username>/flask-mongo-app:v1 .

**Push Image to Docker Registry**
docker login
docker push <docker-username>/flask-mongo-app:v1

**Kubernetes Setup**
Start Minikube
minikube start


**MongoDB Deployment**

## MongoDB Features

Authentication enabled

Deployed using StatefulSet

Persistent storage using PV and PVC

Internal-only access using ClusterIP service

## Apply MongoDB Resources

kubectl apply -f k8s/mongo-secret.yaml
kubectl apply -f k8s/mongo-pv.yaml
kubectl apply -f k8s/mongo-pvc.yaml
kubectl apply -f k8s/mongo-statefulset.yaml
kubectl apply -f k8s/mongo-service.yaml


**Flask Application Deployment**
## Apply Flask Resources
kubectl apply -f k8s/flask-deployment.yaml
kubectl apply -f k8s/flask-service.yaml

Flask is deployed using a Deployment

Minimum replicas: 2

**Accessing the Application**
Get Application URL
minikube service flask-service --url

**Test Endpoints**
curl http://<URL>/
curl -X POST -H "Content-Type: application/json" -d '{"sampleKey":"sampleValue"}' http://<URL>/data
curl http://<URL>/data

**MongoDB Authentication**

MongoDB authentication is enabled using Kubernetes Secrets.
The Flask application connects securely using environment variables.

Connection string format:

mongodb://<username>:<password>@mongodb:27017

**Persistent Storage**

MongoDB uses Kubernetes PersistentVolume (PV) and PersistentVolumeClaim (PVC) to ensure data is preserved even if pods restart.

**Autoscaling**
Horizontal Pod Autoscaler (HPA)

Minimum replicas: 2

Maximum replicas: 5

CPU utilization threshold: 70%

Autoscaling is enabled using Kubernetes HPA.

**DNS Resolution in Kubernetes**

Kubernetes provides built-in DNS for service discovery.
Each service is assigned a DNS name accessible within the cluster.

In this setup:

MongoDB Service name: mongodb

Flask application connects to MongoDB using the service name instead of an IP address

This ensures reliable inter-pod communication even when pods are recreated.

**Resource Requests and Limits**

Resource requests and limits are configured for both Flask and MongoDB pods.

Configured Values

CPU request: 0.2

CPU limit: 0.5

Memory request: 250Mi

Memory limit: 500Mi

Requests guarantee minimum resources, while limits prevent excessive resource usage.

**Testing Scenarios**
## Database Testing

Inserted data using POST /data

Retrieved data using GET /data

Restarted MongoDB pod and verified data persistence

## Autoscaling Testing

Generated CPU load on Flask pods

Observed automatic scaling from 2 replicas up to higher replicas

Verified scale-down after load reduction

**Design Choices**

StatefulSet for MongoDB: Ensures stable network identity and persistent storage

ClusterIP Service for MongoDB: Restricts database access within the cluster

Deployment for Flask: Enables easy scaling and rolling updates

CPU-based HPA: Simple and efficient autoscaling approach

**Alternatives Considered**

Using NodePort for MongoDB (rejected for security reasons)

Using Deployment instead of StatefulSet for MongoDB (rejected due to persistence requirements)