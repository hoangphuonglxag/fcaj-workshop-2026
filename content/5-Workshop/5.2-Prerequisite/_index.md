---
title: "Local Docker Environment Setup"
menuTitle: "Prerequisites & Docker"
date: 2024-10-01
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

## 1. Prerequisites

To develop and test the entire Lakehouse pipeline locally at zero AWS cost:
- **Python `>= 3.11`**
- **Docker Desktop / Docker Compose**
- **AWS CLI v2 & AWS CDK CLI** (for synthesizing and deploying to AWS)

---

## 2. Clone Repository & Set Up Python Virtual Environment

```bash
git clone https://github.com/nguyendinhtanloc-Org/aws-workshop.git
cd aws-workshop

python3 -m venv venv
source venv/bin/activate          # Windows: .\venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
```

---

## 3. Launch the 4-Container Docker Compose Harness

The local stack mirrors our production AWS architecture:
- **LocalStack (`:4566`):** Emulates S3 Raw, DynamoDB (`orders`, `watchlist`, `state`), SQS FIFO & DLQ.
- **MinIO (`:9000` / Console `:9001`):** S3-compatible object storage hosting the `warehouse` bucket (Bronze JSON, Iceberg Parquet & metadata).
- **Iceberg REST Catalog (`:8181`):** Iceberg metadata catalog (mirrors AWS Glue Data Catalog).
- **Trino 435 (`:8080`):** SQL execution engine matching Amazon Athena Engine v3 syntax.

```bash
cp .env.example .env
docker compose up -d

# Initialize LocalStack S3, DynamoDB, SQS and MinIO warehouse bucket
python3 scripts/init_local_env.py
python3 scripts/validate_local_env.py
```
