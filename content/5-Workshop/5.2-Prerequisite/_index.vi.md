---
title: "Chuẩn Bị Môi Trường Local Docker"
menuTitle: "Chuẩn Bị Môi Trường"
date: 2024-10-01
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

## 1. Yêu Cầu Công Cụ

Để chạy toàn bộ pipeline Lakehouse ở máy cục bộ (không tốn phí AWS khi phát triển và kiểm thử), cần chuẩn bị:
- **Python `>= 3.11`**
- **Docker Desktop / Docker Compose**
- **AWS CLI v2 & AWS CDK CLI** (dùng khi synth/deploy lên AWS)

---

## 2. Clone Mã Nguồn & Cài Đặt Môi Trường Python

```bash
git clone https://github.com/nguyendinhtanloc-Org/aws-workshop.git
cd aws-workshop

python3 -m venv venv
source venv/bin/activate          # Windows: .\venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
```

---

## 3. Khởi Động Docker Compose Harness (4 Containers)

Môi trường local giả lập đầy đủ hạ tầng AWS với 4 container có healthcheck:
- **LocalStack (`:4566`):** Giả lập S3 Raw, DynamoDB (`orders`, `watchlist`, `state`), SQS FIFO & DLQ.
- **MinIO (`:9000` / Console `:9001`):** Lưu trữ Object Storage cho bucket `warehouse` (Bronze JSON, Iceberg Parquet & Metadata).
- **Iceberg REST Catalog (`:8181`):** Quản lý metadata catalog Apache Iceberg (tương đương AWS Glue Data Catalog).
- **Trino 435 (`:8080`):** Engine truy vấn SQL khớp cú pháp với Amazon Athena Engine v3.

```bash
cp .env.example .env
docker compose up -d

# Khởi tạo S3, DynamoDB, SQS trên LocalStack và bucket warehouse trên MinIO
python3 scripts/init_local_env.py
python3 scripts/validate_local_env.py
```
