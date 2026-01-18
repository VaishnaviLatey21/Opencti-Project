# OpenCTI Deployment on AWS (Kubernetes)

## 📌 Overview

This repository contains the **production-ready Kubernetes deployment** for **OpenCTI (Open Cyber Threat Intelligence Platform)** on **AWS EC2**, implemented using **enterprise-grade DevOps, security, and observability best practices**.

The deployment is designed to be:

- Highly Available  
- Secure  
- Scalable  
- Observable  
- GitOps-driven  

All core dependencies (OpenSearch, Redis, RabbitMQ) are deployed **externally and independently** using Helm charts and Kubernetes Operators.

---

## 🔐 Security Design

### Container Security
- Containers run as **non-root users**
- **Read-only root filesystem**
- Linux capabilities dropped
- Images pulled from **private Amazon ECR**
- Image vulnerability scanning using **Trivy**

### Kubernetes Security
- Dedicated ServiceAccount for OpenCTI
- Least-privilege **RBAC** (Role & RoleBinding)
- Namespace-level isolation
- Pod Anti-Affinity and Topology Spread Constraints
- Pod Security Context enforced

### Secrets Management
- No secrets committed to Git
- Sensitive configuration stored in **AWS Secrets Manager**
- Secrets synced into Kubernetes using **External Secrets Operator**
- Non-sensitive configuration stored in ConfigMaps

---

## 📦 Dependencies Deployment

All dependencies are deployed in a **separate Kubernetes namespace** (`opencti-deps`) to ensure isolation and independent lifecycle management.

### OpenSearch
- Installed using Helm
- Persistent storage using AWS EBS (gp3)
- PodDisruptionBudget enabled
- Anti-affinity and zone-aware scheduling
- Security plugin enabled
- Images pulled from private Amazon ECR

### Redis
- Installed using Helm (Bitnami chart)
- Replication enabled for high availability
- Authentication enabled
- Persistent storage configured using EBS
- Private ECR image usage

### RabbitMQ
- Deployed using **RabbitMQ Cluster Operator**
- Operator-managed StatefulSet
- Persistent volumes per replica
- Internal-only service exposure
- Highly available cluster configuration

---

## 🚀 Deployment Workflow

### 1️. Prerequisites
- AWS EC2 instances (minimum 2 vCPU and 8 GB RAM per node)
- Self-managed Kubernetes cluster
- Amazon ECR repositories created and accessible
- Amazon S3 bucket created
- IAM permissions configured for Secrets Manager and S3
- Helm installed on deployment host

---

### 2. Deploy Core Dependencies
# OpenSearch

```bash
helm install opensearch opensearch/opensearch \
  -n opencti-deps \
  -f dependencies/opensearch/opensearch-values.yaml
```

# Redis

```bash
helm install redis bitnami/redis \
  -n opencti-deps \
  -f dependencies/redis/redis-values.yaml
```

# RabbitMQ Operator

```bash
kubectl apply -f https://github.com/rabbitmq/cluster-operator/releases/latest/download/cluster-operator.yml
kubectl apply -f dependencies/rabbitmq/rabbitmqcluster.yaml
```

---

### 3. Deploy OpenCTI Application

```bash
helm install opencti helm/opencti \
  -n opencti-prod \
  -f helm/opencti/prod-values.yaml
``` 

---

## 🌐 Ingress & TLS

- NGINX Ingress Controller used for traffic routing
- TLS certificates issued via Let’s Encrypt
- HTTPS enforced for all external access
- Ingress rules managed through Helm values

---

## 📊 Observability

### Monitoring
- Prometheus Operator deployed in observability namespace
- ServiceMonitor configured for OpenCTI
- Horizontal Pod Autoscaler enabled using CPU and memory metrics
- Metrics visualized via Grafana dashboards

### Logging
- Fluent Bit deployed as a DaemonSet
- Container logs forwarded to Loki
- Centralized log visualization using Grafana
