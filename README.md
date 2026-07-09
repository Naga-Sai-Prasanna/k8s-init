# Kubernetes Init Container with AWS Secrets Manager

## Overview

This project demonstrates how to securely initialize a MySQL database on Kubernetes using an **Init Container**. Instead of storing database credentials inside the container image, the Init Container retrieves the MySQL root password from **AWS Secrets Manager** and shares it with the MySQL container through a shared volume.

This approach improves security by separating secret management from the application container.

---

## Architecture

```
AWS Secrets Manager
        │
        ▼
 Init Container (AWS CLI)
        │
 Shared Volume (emptyDir)
        │
        ▼
 MySQL Container
        │
 Reads Secret
        │
 Starts MySQL
```

---

## Repository Structure

```
k8s-init/
├── db/
├── Dockerfile
├── secret-reader.sh
├── manifest.yaml
└── README.md
```

---

## Features

- Custom MySQL Docker image
- Init Container for secret retrieval
- AWS Secrets Manager integration
- Shared volume communication
- Secure secret injection
- Automatic database initialization

---

## Prerequisites

- Docker
- Kubernetes Cluster (EKS)
- kubectl
- AWS Secrets Manager
- AWS CLI
- Docker Hub Account

---

## Deployment

### Build Docker Image

```bash
docker build -t <dockerhub-user>/mysql:1.5.0 .
docker push <dockerhub-user>/mysql:1.5.0
```

### Deploy to Kubernetes

```bash
kubectl create namespace roboshop

kubectl apply -f manifest.yaml
```

---

## Verification

Check Pod status:

```bash
kubectl get pods -n roboshop
```

View logs:

```bash
kubectl logs <pod-name> -n roboshop
```

Connect to MySQL:

```bash
kubectl exec -it <pod-name> -n roboshop -- bash

mysql -u root -p
```

---

## Technologies Used

- Kubernetes
- Docker
- MySQL
- Amazon EKS
- AWS Secrets Manager
- AWS CLI

---

## Key Learnings

- Working with Init Containers
- Sharing data using emptyDir volumes
- Secure secret management
- Custom Docker entrypoint scripts
- Initializing applications before startup

---

## Author

**Prasanna**

AWS | Kubernetes | Docker | Terraform | Jenkins | DevOps