---
title: "Workshop - GHN Logistics Analytics Platform (Data Lakehouse)"
menuTitle: "Workshop (GHN Lakehouse)"
date: 2026-12-16
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

- **Workshop Source Code:** [https://github.com/nguyendinhtanloc-Org/aws-workshop/](https://github.com/nguyendinhtanloc-Org/aws-workshop/)
- **Project Team:** HelloWorld Group (5 members — Contract-Driven Independent Domains)
- **Direct Ownership:** **Member 2 – Real-Time Serving & State Machine Engineer** *(Dinh Hoang Phuong)*
- **Deployment Status:** Fully verified on **Local Docker (LocalStack + MinIO + Iceberg REST + Trino 435)** passing all Unit Tests & **6/6 Chaos Tests**; deployed 5 **AWS CDK (Python)** stacks to AWS Cloud (`CREATE_COMPLETE`) and verified across AWS Console (SQS FIFO, DynamoDB, Step Functions, Athena v3 Iceberg, CloudWatch, QuickSight).

---

## 5-Module Architecture Overview

The platform ingests, serves in real time, and analyzes **Giao Hang Nhanh (GHN)** logistics waybill events on AWS using a **Webhook-first + SQS FIFO + DynamoDB + Serverless Apache Iceberg (Athena v3)** architecture split into 5 independent domains:

| Module | Owner | Core Components |
|--------|-------|-----------------|
| **Module 01** | Member 1 — Nguyen Tien Dat *(Tech Lead & Webhook)* | Docker Compose Harness, API Gateway + HMAC-SHA256 Webhook Receiver, S3 Raw, SQS FIFO, Reconciliation Lambda |
| **Module 02 (Primary Ownership)** | **Member 2 — Dinh Hoang Phuong *(Serving & State Machine)*** | **Lambda Processor, Two-Level Hierarchical State Machine (`transformer.py`), DynamoDB Conditional Writes (`ddb_writer.py`, `< 15 ms`), Bronze Parquet dump & CDK `ProcessingStack`** |
| **Module 03** | Member 3 — Nguyen Dinh Tan Loc *(Lakehouse & Athena Iceberg)* | Medallion Data Lakehouse on Apache Iceberg (Bronze → Staging → Silver → Gold), Trino/Athena v3 SQL `MERGE INTO`, `OPTIMIZE`/`VACUUM`, AWS CDK `AnalyticsStack` & Step Functions |
| **Module 04** | Member 4 — Nguyen Vu Minh *(Security & Compliance)* | Law 91/2025/QH15, KMS CMK, S3 Lifecycle, Masking View `orders_masked`, `redact_order.py` (`REDACTED`) |
| **Module 05** | Member 5 — Vo Minh Khoi *(QA, Chaos & BI)* | 10,000-order Simulator, 6 Chaos Test scenarios (`TC-01` → `TC-06`), Amazon QuickSight KPI Dashboard |

---

## 11 Hands-on Implementation Chapters

1. [5.1 - Architecture Overview & ADR 005](./5.1-Workshop-overview/) — 5-module design & why Athena v3 Serverless Iceberg replaces Glue PySpark
2. [5.2 - Local Docker Prerequisites](./5.2-Prerequisite/) — Python setup and Docker Compose (LocalStack, MinIO, Iceberg REST, Trino 435)
3. [5.3 - Lakehouse & Apache Iceberg DDL](./5.3-Iceberg-DDL/) — Creating `bronze_staging`, `ghn_analytics`, and partitioned Iceberg tables
4. [5.4 - Bronze Flow & Staging Projection](./5.4-Bronze-Staging/) — Immutable JSON (`raw_uri`), malformed payload quarantine (`quarantine_records`), and Staging projection
5. [5.5 - Silver Layer & Two-Level State Machine (`MERGE INTO`)](./5.5-Silver-Merge/) — Append-only `order_events` & out-of-order / clock-skew resilient `orders`
6. [5.6 - Gold KPIs & Table Maintenance (`OPTIMIZE` / `VACUUM`)](./5.6-Gold-Maintenance/) — Aggregating `delivery_kpis`, `shop_daily_kpis`, `route_kpis` and `BIN_PACK` compaction
7. [5.7 - Masking View (Law 91/2025) & QuickSight BI](./5.7-Masking-BI/) — PII masking via `orders_masked` and 7 PII-free BI KPIs
8. [5.8 - AWS CDK (Python) & Step Functions](./5.8-AWS-CDK/) — Deploying `AnalyticsStack`: Glue Catalog, Athena v3 Workgroup & 2 State Machines
9. [5.9 - Automated Testing & Chaos Suite](./5.9-Testing/) — Running Unit Tests, `validate_lakehouse.py`, `verify_webhook_replay.py` & 6 Chaos Tests
10. [5.10 - Cost Estimation (~$40/month)](./5.10-Cost/) — Service-by-service breakdown & keeping Lakehouse compute under $2/month
11. [5.11 - Resource Clean-up](./5.11-Cleanup/) — Tearing down local Docker services and AWS CDK stacks

---

## Data Flow & Detailed Architecture

![Overall GHN Logistics Analytics Platform Architecture](/images/2-Proposal/ghn_platform_architecture.svg)

![Medallion Data Lakehouse – Apache Iceberg Architecture](/images/2-Proposal/ghn_lakehouse_medallion.svg)
