---
title: "Proposal - GHN Logistics Analytics Platform"
menuTitle: "Proposal (GHN Lakehouse)"
date: 2026-12-16
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

- **Project Team:** HelloWorld Group (5 members — Nguyen Tien Dat, Dinh Hoang Phuong, Nguyen Dinh Tan Loc, Nguyen Vu Minh, Vo Minh Khoi)
- **Author:** Dinh Hoang Phuong (Data Engineering – Member 2: Real-Time Serving & State Machine Engineer)
- **System Role:** Merchant Data Platform integrating with Giao Hang Nhanh (GHN) shipping services
- **Project Repository:** [https://github.com/nguyendinhtanloc-Org/aws-workshop/](https://github.com/nguyendinhtanloc-Org/aws-workshop/)
- **Status:** Finalized architecture, verified on Local Docker Harness (Trino 435 + MinIO + Iceberg REST + LocalStack), 5 AWS CDK stacks deployed to AWS Cloud

---

## 1. Executive Summary

The platform ingests, processes in real time, and analyzes **Giao Hang Nhanh (GHN)** shipment events on AWS via two dedicated paths:

| Aspect | Real-Time Serving Path | Analytical Lakehouse Path |
|--------|------------------------|---------------------------|
| **Primary Source** | GHN Webhook (push) | Webhook + daily 03:00 reconciliation |
| **Storage Layer** | Amazon DynamoDB (point lookup) | **Apache Iceberg on S3** (Bronze → Staging → Silver → Gold) |
| **Compute Engine** | AWS Lambda | **Amazon Athena Engine v3 Serverless** (`MERGE INTO`) |
| **Data Freshness** | `< 5 seconds` | `<= 60 minutes` |
| **Consumers** | Customer Support, Operations | BI / Analytics (Amazon QuickSight) |

### Three Core Architectural Decisions
1. **Webhook-first, polling strictly for reconciliation:** Polling 60,000–90,000 open orders every 5 minutes generates 17–26M API calls/day and triggers GHN rate-limiting (`429`). Polling runs once daily at `03:00` solely to heal missed webhooks.
2. **Apache Iceberg + Athena v3 Serverless over Scheduled Glue PySpark (ADR 005):** Orders transition 5–7 times across their lifecycle, requiring row-level upserts. Serverless **Athena v3 `MERGE INTO`** achieves this for **under $2/month**, avoiding `$30–$60/month` hourly Glue Spark clusters.
3. **Immutable Terminal States (Two-Level State Machine):** Terminal orders (`delivered`, `returned`, `cancelled`, etc.) are never overwritten by delayed stale events, while valid second delivery attempts (`delivery_attempt = 2`) are cleanly preserved.

Estimated total monthly cost: **~$40/month**, comfortably within the `$200` 3-month AWS credit budget.

---

## 2. Context & Business Problem

Three domain characteristics drive the platform architecture:
- **Scale:** ~30,000 orders/day with 60,000–90,000 active open orders at any given time.
- **Mutable Lifecycle:** Orders undergo 5–7 status transitions (`ready_to_pick` → `picking` → `storing` → `delivering` → `delivered`), requiring ACID upsert semantics rather than append-only Parquet files.
- **No List-Orders API:** GHN requires an explicit `order_code` to fetch order details, making the active Watchlist a stateful pipeline table in DynamoDB.

---

## 3. Objectives & Scope

### Objectives
- Capture **100% of shipment status transitions**, including recovery from webhook network drops.
- Deliver single-order point lookups in DynamoDB under **`15 ms`**.
- Refresh operational BI KPIs (FADR, Return Rate, OTDR, Lead Time) within **`<= 60 minutes`**.
- Comply with **Vietnam Personal Data Protection Law 91/2025/QH15**: BI consumers query masked views (`orders_masked`) with zero raw PII exposure.

### Out-of-Scope
- Product catalog, inventory management, and cash-on-delivery accounting reconciliation.
- Replacing the merchant's internal OMS.

---

## 4. System Architecture (5 Independent Modules)

![GHN Logistics Analytics Platform — AWS Architecture](/images/5-Workshop/aws-architecture.png)
*Figure 1: End-to-End Serverless Dual-Path Architecture — GHN Logistics Analytics Platform on AWS (`ap-southeast-1`) — [Download draw.io XML](/files/aws-architecture.drawio.xml)*

![Apache Iceberg Medallion Lakehouse Architecture](/images/2-Proposal/ghn_lakehouse_medallion.svg)
*Figure 2: Detailed Apache Iceberg Medallion Lakehouse Architecture*

### Data Layers & Single Source of Truth

| Layer | Storage | Single Source of Truth For | Retention |
|-------|---------|----------------------------|-----------|
| **Raw** | S3 `raw/` | Immutable backup of all incoming Webhook/API payloads | 30 days Standard → Glacier, expires at 365 days |
| **Bronze & Staging** | S3 `bronze_staging/` (JSON + Iceberg) | Normalized analytical staging & `quarantine_records` | 7–30 day rolling buffer |
| **Silver** | Iceberg `ghn_analytics.orders` & `order_events` | Current order state + append-only event audit log | Unlimited |
| **Gold** | Iceberg `ghn_analytics.delivery_kpis`, `shop_daily_kpis`, `route_kpis` | Aggregated operational KPIs (zero PII columns) | Unlimited |
| **Serving** | DynamoDB (`orders`, `watchlist`, `state`) | Sub-15ms single-order lookup & distributed fencing lease | Unlimited |
| **Dead-Letter** | SQS DLQ | Failed/malformed payloads replayable via `replay_dlq.py` | 14 days |

---

## 5. Core Design: Real-Time Serving & Two-Level State Machine (Member 2 Ownership)

The deterministic priority rule preventing clock-skew and out-of-order corruption is engineered in **Member 2** on DynamoDB (`transformer.py`, `ddb_writer.py`) and enforced identically across Apache Iceberg (`sql/03_merge_orders.sql`):

```text
is_terminal DESC > delivery_attempt DESC > phase_rank DESC > updated_at DESC
```

1. **Terminal Immunity:** The 7 terminal states (`delivered`, `returned`, `cancelled`, `lost`, `damage`, `scrap`, `exception`) are protected via DynamoDB `ConditionExpression` (`is_terminal = true`) and cannot be overwritten by stale events.
2. **Delivery Attempt Tracking:** Computed from the `log` history array (`1 + prior delivery_fail count`). Since `delivery_fail` is non-terminal, retry attempts (`attempt = 2`) validly supersede failed attempts (`attempt = 1`).
3. **Idempotent Serving (`< 15 ms`) & Bronze Handoff:** Duplicate or stale events return `DUPLICATE` (no-op) cleanly without polluting SQS DLQ, while normalized records are written to Bronze Parquet for Lakehouse curation.

---

## 6. Security, Testing & Monthly Cost Estimation

### Security & Compliance (Law 91/2025/QH15)
- **Encryption at-rest:** KMS Customer Managed Keys (with rotation) on S3 Raw/Curated; AWS-managed KMS on DynamoDB & SQS.
- **BI Masking View:** `ghn_analytics.orders_masked` masks `to_phone` (`090*****89`) and `to_name` (`N***`).
- **Right to be Forgotten:** `scripts/redact_order.py` atomically replaces PII with `'REDACTED'` across DynamoDB and Iceberg `silver.orders`.

### Automated Verification
- **69/69 Unit Tests** passing offline (`python3 run_tests.py`).
- **6 Chaos Scenarios (`TC-01` → `TC-06`)** verified on Docker (Trino 435 + MinIO + Iceberg REST + LocalStack) covering FIFO ordering, 2nd-attempt retries, out-of-order protection, idempotent event logs, `log` array explosion, and Athena/Trino SQL parity.

### Monthly Cost Estimate

| AWS Service | Estimated Specification & Load | Monthly Cost (USD) |
|-------------|--------------------------------|--------------------|
| **API Gateway + Lambda** | Webhook Receiver (~100k req/mo) + Processor + Reconciler | ~$1.20 |
| **SQS FIFO + DLQ** | Per-order FIFO sequencing queue | ~$0.40 |
| **Amazon S3** | 10 GB Raw (Glacier) + 20 GB Silver/Gold Iceberg | ~$1.20 |
| **Amazon DynamoDB** | On-demand (~1M writes + 2M reads/month) | ~$2.50 |
| **Amazon Athena v3 Serverless** | 24 hourly `MERGE INTO` runs (~50 MB scan each) + BI queries | ~$1.50 |
| **Amazon QuickSight** | 1 Author + Reader sessions | ~$29.00 |
| **KMS, CloudWatch, Secrets Manager** | Key rotation, 14-day log retention, budget alerts | ~$4.50 |
| **Total** | **Full End-to-End Platform** | **~$40.30 / month** |

---

## References

- [GitHub Repository: GHN Logistics Analytics Platform](https://github.com/nguyendinhtanloc-Org/aws-workshop/)
- [Apache Iceberg Documentation](https://iceberg.apache.org/docs/latest/)
- [Amazon Athena Iceberg Tables Guide](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html)
- [AWS CDK Python Reference](https://docs.aws.amazon.com/cdk/api/v2/python/)
