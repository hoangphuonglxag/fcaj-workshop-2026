---
title: "Architecture Overview & ADR 005"
menuTitle: "Overview & ADR 005"
date: 2024-10-01
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## 1. Context & Role of Module 03 (Data Lakehouse)

In the **GHN Logistics Analytics Platform** ([aws-workshop](https://github.com/nguyendinhtanloc-Org/aws-workshop/)), shipment telemetry introduces three key engineering challenges:
- **Volume:** ~30,000 orders/day (~1,250 records/hour) with 60,000–90,000 concurrent open orders.
- **Mutable Order Lifecycle:** Each order transitions 5–7 times, requiring **row-level ACID upserts (`MERGE INTO`)** rather than immutable raw Parquet appends.
- **Out-of-Order & Clock Skew:** Delayed webhooks or replays beyond SQS FIFO's 5-minute deduplication window must never corrupt terminal states.

As **Member 3 – Data Lakehouse & Athena Iceberg Engineer**, I owned the **Apache Iceberg Medallion Lakehouse** converting data across **Bronze** → **Bronze Staging** → **Silver** (`order_events`, `orders`) → **Gold** (`delivery_kpis`, `shop_daily_kpis`, `route_kpis`).

![GHN Logistics Analytics Platform — AWS Architecture](/images/5-Workshop/aws-architecture.png)
*Figure 1: End-to-End Serverless Dual-Path Data Lakehouse Architecture on AWS (`ap-southeast-1`) — [Download draw.io XML](/files/aws-architecture.drawio.xml)*

---

## 2. ADR 005: Amazon Athena v3 Serverless Iceberg over Scheduled Glue PySpark

| Criterion | Scheduled AWS Glue 5.0 PySpark | Amazon Athena Engine v3 + Apache Iceberg (Selected) |
|-----------|--------------------------------|-----------------------------------------------------|
| **Pricing Model** | Billed per DPU-hour (min 2 DPUs + 2–3 min startup overhead) | `$5.00 / TB` scanned with rolling Partition Pruning |
| **Estimated Cost (30k orders/day)** | `$30 – $60 / month` | **`< $2.00 / month`** (> 90% compute cost savings) |
| **Cold-Start Latency** | 2 – 3 minutes per job trigger | **Zero cold-start** (instant serverless SQL) |
| **Local Dev Parity** | Heavy local Spark setup | **Trino 435** in Docker matching Athena v3 SQL dialect |
| **ACID & Maintenance** | Supported | Native `MERGE INTO`, `UPDATE`, `OPTIMIZE BIN_PACK`, `VACUUM` |

---

## 3. Owned Codebase Artifacts (Member 3)

- **SQL DDL/DML/Maintenance (`sql/`):** `01_create_iceberg_tables.sql`, `02_merge_order_events.sql`, `03_merge_orders.sql`, `04_maintenance.sql`, `06_create_local_lakehouse.sql`, `07_refresh_gold_kpis.sql`, `09_refresh_shop_daily_kpis.sql`, `10_refresh_route_kpis.sql`.
- **Runtime & Scripts:** `src/shared/trino_client.py`, `src/lambda/processor/bronze.py`, `scripts/init_lakehouse_local.py`, `scripts/project_bronze_to_staging.py`, `scripts/run_lakehouse_local.py`, `scripts/demo_lakehouse_dataset.py`, `scripts/validate_lakehouse.py`.
- **AWS CDK & Tests:** `cdk/stacks/analytics_stack.py`, `tests/test_lakehouse_projection.py`, `tests/test_analytics_stack.py`.
