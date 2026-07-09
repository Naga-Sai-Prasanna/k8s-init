# Kubernetes MySQL Init Container Secret Injection

## Overview

This project demonstrates how to securely deploy MySQL on Kubernetes using an **Init Container** to fetch the MySQL root password from **AWS Secrets Manager**.

The MySQL container does not directly communicate with AWS Secrets Manager. Instead, an init container retrieves the secret and stores it in a shared volume. Before MySQL starts, a custom entrypoint script reads the secret and exports it as `MYSQL_ROOT_PASSWORD`.

---

# Architecture

```
                 AWS Secrets Manager
                         |
                         |
                         v
                Kubernetes Init Container
                  (amazon/aws-cli)
                         |
                         |
             Fetch MYSQL_ROOT_PASSWORD
                         |
                         |
                         v
              Shared emptyDir Volume

              /secrets/mysql-secret-reader.txt

                         |
                         |
                         v

              Custom MySQL Container
                 (mysql:8.0)

                         |
                         |
                         v

              MySQL Database Running
```

---

# Why Init Container?

## Without Init Container

If we directly fetch secrets inside the MySQL container:

- AWS CLI needs to be installed inside MySQL image.
- Docker image size increases.
- Database container needs AWS permissions.
- Security risk increases.
- Container responsibility becomes more complex.

---

## With Init Container

Using an init container provides:

- Separation of responsibilities.
- Smaller application image.
- Better security.
- Secret fetching happens before application starts.
- MySQL container only handles database operations.

---

# Repository Structure

```
k8s-init/
│
├── Dockerfile
│
├── secret-reader.sh
│
├── manifest.yaml
│
└── db/
    └── *.sql
```

---

# Docker Image Creation

The custom image is created from the official MySQL image.

Reference:

https://github.com/docker-library/mysql/blob/master/Dockerfile.debian


## Dockerfile

```dockerfile
FROM mysql:8.0

COPY db/ /docker-entrypoint-initdb.d/

COPY secret-reader.sh /usr/local/bin/secret-reader.sh

RUN chmod +x /usr/local/bin/secret-reader.sh

ENTRYPOINT ["/usr/local/bin/secret-reader.sh"]
```

---

# Secret Reader Script

File:

```
secret-reader.sh
```

The script performs the following steps:

1. Checks whether the secret file exists.
2. Reads the password from shared volume.
3. Exports it as `MYSQL_ROOT_PASSWORD`.
4. Removes the secret file.
5. Starts MySQL.

```bash
#!/bin/bash


if [ -f /secrets/mysql-secret-reader.txt ]; then

    PASSWORD=$(cat /secrets/mysql-secret-reader.txt)

    echo "Password accessed successfully"

else

    echo "Cannot find secret file"

    exit 1

fi


export MYSQL_ROOT_PASSWORD=$PASSWORD


rm /secrets/mysql-secret-reader.txt


exec /usr/local/bin/docker-entrypoint.sh mysqld
```

---

# Build Docker Image

Clone repository:

```bash
git clone <repository-url>

cd k8s-init
```

Copy database initialization scripts:

```bash
cp -r ../roboshop-docker/mysql/db .
```

Build image:

```bash
docker build -t kopparthiprasanna/mysql:1.5.0 .
```

Login Docker Hub:

```bash
docker login -u kopparthiprasanna
```

Push image:

```bash
docker push kopparthiprasanna/mysql:1.5.0
```

---

# AWS Secrets Manager

Secret stored in AWS Secrets Manager:

```
roboshop/dev/mysql_root_password
```

Retrieve secret:

```bash
aws secretsmanager get-secret-value \
--secret-id roboshop/dev/mysql_root_password \
--query SecretString \
--output text | jq -r .MYSQL_ROOT_PASSWORD
```

Example output:

```
RoboShop@1
```

---

# Kubernetes Deployment

Create namespace:

```bash
kubectl create namespace roboshop
```

Deploy MySQL:

```bash
kubectl apply -f manifest.yaml
```

---

# Deployment Flow

## Step 1: Pod Creation

Kubernetes creates the pod.

```
Pod
 |
 |
 v
Init Container Starts
```

---

## Step 2: Secret Fetching

Init container runs AWS CLI:

```
AWS Secrets Manager

        |
        |
        v

MYSQL_ROOT_PASSWORD

        |
        |
        v

/secrets/mysql-secret-reader.txt
```

---

## Step 3: MySQL Startup

After init container completes:

```
MySQL Container Starts
```

The custom entrypoint script:

```
Read Secret
     |
     v
Export MYSQL_ROOT_PASSWORD
     |
     v
Remove Secret File
     |
     v
Start MySQL
```

---

# Kubernetes Manifest

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: mysql
  namespace: roboshop

spec:

  selector:
    matchLabels:
      app: mysql


  template:

    metadata:
      labels:
        app: mysql


    spec:

      initContainers:

      - name: secret-reader

        image: amazon/aws-cli

        command:

        - sh
        - -c

        - |
          aws secretsmanager get-secret-value \
          --secret-id roboshop/dev/mysql_root_password \
          --query SecretString \
          --output text | jq -r .MYSQL_ROOT_PASSWORD \
          > /secrets/mysql-secret-reader.txt

          echo "Secret placed successfully"


        volumeMounts:

        - name: mysql-secret
          mountPath: /secrets



      containers:

      - name: mysql

        image: kopparthiprasanna/mysql:1.5.0


        volumeMounts:

        - name: mysql-secret
          mountPath: /secrets



      volumes:

      - name: mysql-secret

        emptyDir: {}
```

---

# Verify Deployment

Check pods:

```bash
kubectl get pods -n roboshop
```

Example:

```
NAME                    STATUS

mysql-xxxxxxxx           Running
```

---

Check logs:

```bash
kubectl logs mysql-xxxxxxxx -n roboshop
```

Expected:

```
Password accessed successfully
```

---

# Connect To MySQL

Enter MySQL pod:

```bash
kubectl exec -it mysql-xxxxxxxx -n roboshop -- bash
```

Login:

```bash
mysql -u root -p
```

Enter password:

```
RoboShop@1
```

---

Verify database:

```sql
show databases;

use cities;

show tables;

select count(*) from cities;
```

---

# Infrastructure Setup

Terraform execution order:

```bash
for i in 00-vpc/ 10-sg/ 20-sg-rules/ 30-bastion/ 60-eks/
do
terraform apply -auto-approve
cd ..
done
```

---

# Technologies Used

| Technology | Purpose |
|------------|---------|
| Kubernetes | Container orchestration |
| AWS EKS | Kubernetes cluster |
| AWS Secrets Manager | Secret management |
| Docker | Container image creation |
| MySQL | Database |
| Terraform | Infrastructure provisioning |
| Init Container | Secret initialization |

---

# Key Learnings

- Init containers run before application containers.
- Shared volumes allow data sharing between containers.
- Secrets should not be stored inside Docker images.
- Application containers should have minimum responsibilities.
- External secret management improves security.
- Kubernetes supports secure multi-container workflows.

---

# Project Outcome

Successfully deployed MySQL on Kubernetes with:

Custom Docker image  
AWS Secrets Manager integration  
Init container secret fetching  
Shared volume communication  
Secure password injection  
Automated MySQL startup  

---
