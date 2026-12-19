---
title: "Gold KPIs & Iceberg Maintenance (OPTIMIZE / VACUUM)"
menuTitle: "Gold KPIs & Maintenance"
date: 2024-10-01
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## 1. Zero-PII Gold Layer Aggregation

Atomic SQL `MERGE INTO` statements (`sql/07_refresh_gold_kpis.sql`, `sql/09_refresh_shop_daily_kpis.sql`, `sql/10_refresh_route_kpis.sql`) compute three BI-ready Gold tables:
- `ghn_analytics.delivery_kpis`: Daily totals, delivered/returned/failed counts, **FADR** (First-Attempt Delivery Rate), **Return Rate**, **Avg Lead Time (hours)**, total COD, and shipping fees.
- `ghn_analytics.shop_daily_kpis`: Per-shop operational leaderboard metrics.
- `ghn_analytics.route_kpis`: Province-to-province route heatmap and SLA attainment metrics.

### Run Silver + Gold Curation Locally
```bash
python3 scripts/run_lakehouse_local.py --date $(date -u +%F) --gold
```

---

## 2. Daily Iceberg Maintenance (`sql/04_maintenance.sql`)

Hourly `MERGE` micro-batches accumulate small Parquet files and historical snapshots. Scheduled maintenance runs daily at **02:00 AM ICT** in a non-overlapping window to avoid **Iceberg Optimistic Concurrency Control (OCC)** commit conflicts:

```sql
-- 1. Prune rolling Staging (> 7 days) and Quarantine (> 30 days) buffers
DELETE FROM bronze_staging.normalized_orders
WHERE ingest_time < current_timestamp - INTERVAL '7' DAY;

DELETE FROM bronze_staging.quarantine_records
WHERE ingest_time < current_timestamp - INTERVAL '30' DAY;

-- 2. Compact small Parquet files (Bin-pack)
OPTIMIZE ghn_analytics.orders REWRITE DATA USING BIN_PACK;
OPTIMIZE ghn_analytics.order_events REWRITE DATA USING BIN_PACK;
OPTIMIZE ghn_analytics.delivery_kpis REWRITE DATA USING BIN_PACK;

-- 3. Expire snapshots older than 7 days
VACUUM ghn_analytics.orders;
VACUUM ghn_analytics.order_events;
VACUUM ghn_analytics.delivery_kpis;
```

Local Trino equivalent:
```bash
python3 scripts/run_lakehouse_local.py --maintain --retention 7d
```
