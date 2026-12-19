---
title: "Proposal"
date: 2026-10-15
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Project: Logistics Data Platform for GHN (GHN Logistics Analytics Platform)

* **Project Team:** HelloWorld Group (5 members — Contract-Driven Independent Domains)
* **Lead Engineer (Member 2):** Dinh Hoang Phuong (Data Engineering / Real-time Serving & State Machine)
* **Shared Project Repository:** [https://github.com/nguyendinhtanloc-Org/aws-workshop/](https://github.com/nguyendinhtanloc-Org/aws-workshop/)
* **System Role:** Enterprise Merchant Data Platform integrating directly with Giao Hang Nhanh (GHN) carrier logistics services
* **Status:** Architecture finalized, comprehensive test suite passing, 5 AWS CDK stacks deployed to AWS Cloud

### Team Division (5 Members)

| Member | Role / Module | Core Scope |
|---|---|---|
| **Member 1** *(Nguyen Tien Dat)* | Tech Lead & Webhook Ingestion | Docker local harness, API Gateway + HMAC-SHA256, Webhook Receiver Lambda, SQS FIFO, 03:00 AM Reconciliation Job |
| **Member 2** *(Dinh Hoang Phuong)* | Real-Time Serving & State Machine | Processor Lambda, 2-Level Hierarchical State Machine (`delivery_attempt`, `phase_rank`, `is_terminal`), DynamoDB Conditional Writes (`< 15 ms`), Bronze Parquet dump |
| **Member 3** *(Nguyen Dinh Tan Loc)* | Data Lakehouse & Athena Iceberg | Apache Iceberg v2 DDL (`silver.order_events`, `silver.orders`, `gold.*`), Athena v3 Serverless `MERGE INTO`, Partition Pruning, AWS Step Functions (`OPTIMIZE`/`VACUUM`) |
| **Member 4** *(Nguyen Vu Minh)* | Data Governance, Security & Compliance | AWS KMS CMK, IAM Least Privilege Matrix, S3 Lifecycle, PII Masking Views & Redaction under Law 91/2025/QH15 |
| **Member 5** *(Vo Minh Khoi)* | QA, Chaos Testing & BI | Webhook & multi-shop dataset simulator, 6-scenario Chaos Test Suite (`TC-01`..`TC-06`), Amazon QuickSight Dashboard |

---

## 1. Executive Summary

The GHN Logistics Analytics Platform is architected to ingest end-to-end delivery lifecycle events from Giao Hang Nhanh (GHN) and serve two distinct enterprise operational and analytical requirements via dedicated decoupled data paths:

| Criteria | Operational Serving Path | Analytical Lakehouse Path |
|---|---|---|
| **Primary Ingestion Source** | Webhooks (real-time event streaming from GHN) | Webhooks + Daily reconciliation batch at 03:00 |
| **Storage Technology** | Amazon DynamoDB (sub-15ms single-order lookups) | Apache Iceberg on Amazon S3 (Silver & Gold Tables) |
| **Compute Engine** | AWS Lambda (Event-driven Processor) | Amazon Athena v3 Serverless (`MERGE INTO` ACID) |
| **Data Freshness** | Less than 5 seconds (Near real-time) | Up to 60 minutes (Micro-batch) |
| **Target Consumers** | Customer Support (CS), Warehouse Operations | Executive Management, BI & Data Analytics Teams |

Three core architectural decisions:

1. **Webhook-First with Daily Reconciliation Polling:** Webhook reception serves as the primary real-time pipeline. Polling all active open orders every 5 minutes would generate 17 to 26 million API calls daily (~200 to 300 requests/sec), resulting in immediate HTTP 429 rate-limiting from GHN. Polling is strictly executed once daily at 03:00 to reconcile dropped webhook packets.
2. **Serverless Apache Iceberg on S3 via Athena v3:** Each delivery order undergoes 5 to 7 status transitions throughout its lifecycle, necessitating row-level upserts. Utilizing Athena v3 serverless `MERGE INTO` accomplishes this at under $2/month, eliminating the substantial operational expense of persistent Glue Spark clusters ($30 - $60/month).
3. **Out-of-Order Resilient State Machine:** Orders reaching terminal fulfillment statuses (`delivered`, `returned`, `cancelled`) are permanently shielded from legacy out-of-order updates, preventing stale event overwrites.

Total estimated infrastructure cost: **~$40/month**, well within the allocated $200 AWS Credit for the 3-month internship program.

---

## 2. Problem Statement and Business Context

GHN serves as a primary shipping carrier for enterprise e-commerce merchants. Air waybill and fulfillment data constitute legal contractual documents and tax accounting evidence, requiring strict compliance with Vietnam Personal Data Protection regulations (**Decree 13/2023/ND-CP** and **Law 91/2025/QH15**).

Three technical characteristics drive the architectural design:

* **Production Scale:** The platform ingests an average of 30,000 new orders daily, maintaining 60,000 to 90,000 active open orders across the fulfillment network at any given moment.
* **High Mutable State:** Each order transitions through 5 to 7 operational states (`ready_to_pick` -> `picking` -> `storing` -> `delivering` -> `delivered`). The dataset is inherently mutable rather than purely append-only.
* **Restricted Upstream Query Interfaces:** GHN does not provide a list-orders endpoint; tracking details require an exact `order_code`. Consequently, active order codes must be maintained as internal pipeline state rather than static configuration.

---

## 3. Project Goals and Scope

### Technical Goals
* Capture 100% of order lifecycle events, ensuring zero data loss even during carrier-to-cloud network interruptions.
* Deliver sub-15ms single-order point lookups for customer support and operational tracking portals.
* Provide operational KPI reports refreshed within 60 minutes of upstream occurrence.
* Enforce regulatory compliance with Law 91/2025/QH15: BI consumers never view raw customer Personally Identifiable Information (PII).

### Out of Scope
* Physical inventory warehousing, product catalog management, and direct cash-on-delivery (COD) reconciliation.
* Replacing core enterprise Order Management Systems (OMS).

---

## 4. Proposed Solution Architecture

![Overall Architecture Diagram of GHN Logistics Analytics Platform](/images/2-Proposal/architechture_proposal.png)

```mermaid
graph TD
  WH[GHN Webhook] --> APIGW[Amazon API Gateway]
  APIGW --> RECEIVER[Webhook Receiver Lambda]
  RECEIVER --> RAW[Amazon S3 Raw]
  RECEIVER --> FIFO[Amazon SQS FIFO]
  CRON[EventBridge Cron 03:00] --> RECON[Reconciliation Lambda]
  RECON --> FIFO
  FIFO --> PROC[Processor Lambda]
  PROC --> DDB[Amazon DynamoDB Orders]
  PROC --> DLQ[Amazon SQS DLQ]
  PROC --> BRONZE[Amazon S3 Bronze Parquet]
  BRONZE --> MERGE[Amazon Athena v3]
  MERGE --> EVENTS[Iceberg silver.order_events]
  MERGE --> ORDERS[Iceberg silver.orders]
  EVENTS --> GOLD[Iceberg gold.delivery_kpis]
  ORDERS --> QS[Amazon QuickSight]
  GOLD --> QS
```

### 4.1. Data Layering and Single Source of Truth

| Layer | Physical Location | Single Source of Truth For | Retention (TTL) |
|---|---|---|---|
| **Raw Layer** | S3 `s3://ghn-lakehouse-raw/` | Pristine audit copy of raw JSON payloads | 30 days (Lifecycle rule) |
| **Bronze Layer** | S3 `s3://ghn-lakehouse-bronze/` | Cleaned intermediate Parquet files | 90 days |
| **Silver Orders** | Apache Iceberg `silver.orders` | Latest validated operational status per order | Indefinite |
| **Silver Events** | Apache Iceberg `silver.order_events` | Append-only complete historical audit log | Indefinite |
| **Gold Layer** | Apache Iceberg `gold.delivery_kpis` | Aggregated daily and route-level KPI metrics | Indefinite |
| **Serving Layer** | Amazon DynamoDB `Orders` table | Sub-15ms operational lookups & deduplication | Indefinite (or order lifespan) |
| **Dead-Letter Queue** | Amazon SQS DLQ | Failed message captures for analysis and replay | 14 days |

### 4.2. Necessity of the Raw S3 Tier
The Webhook Receiver persists raw payloads to Amazon S3 Raw **prior** to publishing messages to SQS FIFO. If downstream consumer workers experience throttling, schema validation errors, or runtime exceptions, original payloads remain intact on S3, enabling complete zero-loss replay workflows.

---

## 5. Detailed Component Engineering

### 5.1. Hierarchical State Machine & Out-of-Order Mitigation

All GHN order statuses are organized into 4 hierarchical phases:

* **Phase 1 - Pick Stage:** `ready_to_pick` -> `picking` -> `picked`
* **Phase 2 - Warehouse Transit Stage:** `storing` -> `sorting` -> `transporting`
* **Phase 3 - Delivery & Retry Loop:** `delivering` -> `delivery_fail` -> (reschedule) -> `delivering`
* **Phase 4 - Terminal States:** `delivered`, `returned`, `cancelled`, `lost`, `damage`, `scrap`, `exception`

Conflict resolution precedence evaluation:

```
is_terminal > delivery_attempt > phase_rank > updated_at
```

1. **Terminal State Immutability:** Once an order reaches a terminal state (such as `delivered`), `is_terminal` is set to `true`. All subsequent legacy packets from prior phases are rejected.
2. **Delivery Attempt Accounting:** `delivery_attempt = 1 + count(delivery_fail events prior to timestamp)`. A second delivery attempt (`attempt = 2`) legitimately supersedes records from the initial attempt (`attempt = 1`).
3. **Phase Rank Ordering:** Within the same delivery attempt, `delivering` (rank 40) cannot overwrite `delivery_fail` (rank 50), regardless of client clock skew.

This state machine logic is uniformly enforced across both **Amazon DynamoDB** (via `ConditionExpression` in Python/boto3) and **Apache Iceberg** (via `ROW_NUMBER()` window functions and SQL `MERGE INTO`).

### 5.2. Multi-Stage Idempotency Guarantees

* **Webhook to SQS FIFO:** Generated deduplication tokens `MessageDeduplicationId = sha256(order_code || status || updated_at || weight || cod)` guarantee automatic message deduplication within a 5-minute sliding window.
* **Processor to DynamoDB:** Partition key `pk = ORDER#{order_code}` coupled with conditional expressions prevents duplicate record creation upon identical retried events.
* **Bronze to Silver Iceberg:** Unique event tokens `event_id = sha256(order_code || status || updated_at)` inserted with `WHEN NOT MATCHED` prevent row amplification during batch re-runs.

---

## 6. Business KPI Definitions

The platform computes 4 essential logistics performance metrics:

1. **First-Attempt Delivery Rate (FADR):**  
   Measures courier delivery success on the very first dispatch attempt:  
   `FADR = (Count of delivered orders with attempt = 1) / (Total orders completing attempt 1)`
2. **Return Rate:**  
   Measures return frequency across order cohorts (7 to 10-day maturation window):  
   `Return Rate = (Count of returned orders) / (Total completed cohort orders)`
3. **On-Time Delivery Rate (OTDR):**  
   Evaluates SLA compliance against promised delivery dates:  
   `OTDR = (Count of delivered orders with delivered_at <= sla_committed_at) / (Total delivered orders)`
4. **Pick-to-Delivery Lead Time:**  
   Average fulfillment transit duration from merchant warehouse pickup to customer receipt:  
   `Lead Time = AVG(delivered_at - picked_at)`

---

## 7. Security, Privacy, and Regulatory Compliance

* **Encryption at Rest:** All data stored across S3, DynamoDB, and SQS is protected with AWS KMS Customer Managed Keys (CMK) featuring automated annual rotation.
* **Dynamic Data Masking for BI:** Secure database views (`ghn_analytics.orders_masked`) redact customer personal information for analytical querying:
  * Customer Phone (`to_phone`): masked to show only prefix and suffix (`090*****89`).
  * Customer Name (`to_name`): truncated to initial character (`N***`).
* **Right to be Forgotten Execution:** Valid subject deletion requests trigger automated updates setting PII fields to `'REDACTED'` across both DynamoDB serving tables and `silver.orders` Iceberg datasets. S3 Raw files automatically expire after 30 days via lifecycle rules.

---

## 8. Quality Assurance & Chaos Testing Matrix

The implementation is backed by a fully offline automated test suite comprising **69 test cases** (`python run_tests.py`), verifying 100% of business logic branches.

Resilience is validated through 6 Chaos Test scenarios executed in LocalStack and Docker Trino Iceberg environments:
* **TC-01:** Absolute event ordering preservation through SQS FIFO message grouping.
* **TC-02:** Multi-attempt delivery retry sequencing (`delivering(1)` -> `delivery_fail` -> `delivering(2)` -> `delivered`).
* **TC-03:** Out-of-order stale event rejection (`delivered` at 11:00 remains uncorrupted when legacy `delivering(1)` arrives at 11:05).
* **TC-04:** Idempotent event logging on identical replay batches without duplicate row growth.
* **TC-05:** Automated historical `log` array unnesting into discrete audit event rows.
* **TC-06:** SQL syntax parity and ACID transaction execution across Trino and AWS Athena v3.

---

## 9. Budget and FinOps Estimation

Monthly AWS infrastructure cost projection for a workload scale of 30,000 orders/day:

| AWS Service | Configuration & Projected Workload | Estimated Cost / Month |
|---|---|---|
| **Amazon API Gateway + AWS Lambda** | Receiver (~100,000 requests/month) + Processor + Reconciliation | ~$1.20 |
| **Amazon SQS FIFO** | Buffered queue enforcing strict per-order sequence | ~$0.40 |
| **Amazon S3** | 10 GB Raw (lifecycle-managed) + 20 GB Silver/Gold Iceberg | ~$1.20 |
| **Amazon DynamoDB** | On-demand pricing (~1M writes + 2M reads/month) | ~$2.50 |
| **Amazon Athena v3 Serverless** | `MERGE INTO` executed 24x daily x ~50 MB scanned + BI queries | ~$1.50 |
| **Amazon QuickSight** | 1 Author License + analytical Reader sessions | ~$29.00 |
| **AWS KMS, CloudWatch, Secrets Manager** | KMS key management, 14-day log retention, Budget alerts | ~$4.50 |
| **Total** | **Complete End-to-End Lakehouse Platform with BI Dashboards** | **~$40.30 / month** |

This operational expenditure sits comfortably within the **$200 AWS Credit** sponsorship for the 3-month internship period.

---

## 10. Risk Assessment and Mitigation Strategies

| Technical Risk | Severity | Potential Impact | Mitigation Strategy |
|---|---|---|---|
| Carrier-to-cloud webhook connection failure | Medium | Event delivery stalls; order tracking temporarily halts | Daily 03:00 reconciliation job automatically scans open orders and catches up missing events; `log` array restores complete audit history |
| Iceberg concurrent commit conflicts (OCC) | Low | Merge job fails due to concurrent data optimization | AWS Step Functions coordinates sequential execution; `OPTIMIZE` and `VACUUM` tasks scheduled at 02:00, separate from hourly merges |
| Upstream carrier introduces unmapped status codes | Medium | Pipeline encounters unrecognized state codes | `unknown_state` policy safely flags unmapped statuses and routes to exception monitoring table without breaking pipeline flow |
| Runaway scan costs from ad-hoc queries | Low | Unexpected billing spikes exceeding credit grant | AWS Budget Alerts trigger notifications at 80% threshold; Athena query controls enforce `bytes_scanned_cutoff_per_query = 10 GB` |

---

## 11. Implementation Roadmap (4 Weeks)

* **Week 1 - Local Emulation Harness & Operational Fast-Path:**  
  Deploy Docker Compose harness (Trino, Iceberg REST, MinIO, LocalStack). Implement hierarchical state machine in `OrderWriter`. Configure API Gateway Webhook Receiver attached to SQS FIFO.
* **Week 2 - Iceberg Lakehouse & Athena Serverless Integration:**  
  Declare `orders` and `order_events` Iceberg table definitions in AWS Glue Data Catalog via AWS CDK. Test idempotent `MERGE INTO` operations.
* **Week 3 - Data Governance & Chaos Verification:**  
  Provision AWS KMS CMK encryption, establish dynamic PII masking views, and validate Right to be Forgotten redaction workflows. Complete all 6 Chaos Test scenarios (TC-01 through TC-06).
* **Week 4 - Staging Cloud Deployment & BI Visualizations:**  
  Synthesize and deploy AWS CDK stacks to AWS Staging environment. Connect Amazon QuickSight and construct operational dashboards tracking 4 core logistics KPIs. Deliver technical documentation and operational runbooks.
