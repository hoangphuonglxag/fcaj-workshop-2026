---
title: "Lakehouse Initialization & Apache Iceberg DDL"
menuTitle: "Iceberg DDL & Catalog"
date: 2024-10-01
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

## 1. Medallion Table Architecture

The Lakehouse defines two schemas (`bronze_staging` and `ghn_analytics`) partitioned by `days(created_date)` and bucketed by `bucket(order_code, 16)` to maximize Partition Pruning in Athena v3 and Trino:

| Schema & Table | Layer | Purpose & Partitioning Strategy |
|----------------|-------|----------------------------------|
| `bronze_staging.ghn_events` | Bronze Metadata | Immutable event metadata with trailing `raw_uri` pointing to the raw JSON payload |
| `bronze_staging.normalized_orders` | Bronze Staging | Flattened, strongly typed records (`timestamp`, `date`, `decimal`) enriched with `delivery_attempt`, `phase_rank`, `lead_time_hours` |
| `bronze_staging.quarantine_records` | Quarantine | Isolates malformed/invalid rows with `failed_rules`, `error_detail`, and `raw_uri` |
| `ghn_analytics.order_events` | Silver (Audit Log) | Append-only transition history unique on `(order_code, status, updated_at, created_date)` |
| `ghn_analytics.orders` | Silver (Current State) | Exactly 1 authoritative current-state row per `(order_code, created_date)` |
| `ghn_analytics.delivery_kpis` | Gold (KPI) | Daily operational KPIs (`total_orders`, `delivered_orders`, `returned_orders`, `avg_lead_time_hours`, `total_cod_amount`), zero PII |
| `ghn_analytics.dim_shops / dim_provinces / dim_services` | Star Schema | Dimension tables synced idempotently via `scripts/sync_dimensions.py` |

---

## 2. Automated Initialization via `init_lakehouse_local.py`

Run the idempotent local initializer (executes `sql/06_create_local_lakehouse.sql` via `src/shared/trino_client.py` and applies safe schema migrations):

```bash
python3 scripts/init_lakehouse_local.py
python3 scripts/sync_dimensions.py --target local
```

**Expected output:**
```text
[PASS] Local Iceberg schemas and tables initialized
  bronze_staging.ghn_events
  bronze_staging.normalized_orders
  bronze_staging.quarantine_records
  ghn_analytics.delivery_kpis
  ghn_analytics.order_events
  ghn_analytics.orders
```
