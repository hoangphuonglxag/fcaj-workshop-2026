---
title: "Bronze Ingestion & Staging Projection"
menuTitle: "Bronze & Staging Projection"
date: 2024-10-01
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## 1. Separating Immutable Bronze from Rebuildable Staging

A core design principle of our Lakehouse is **preserving complete raw lineage**:
- `src/lambda/processor/bronze.py` writes raw normalized JSON payloads to `s3://warehouse/bronze_staging/raw/<event_date>_<ingest_time>_<event_id>.json` and commits a metadata record (including `raw_sha256` and `raw_uri`) into `iceberg.bronze_staging.ghn_events`.
- The `raw_uri` column propagates end-to-end into Silver (`order_events` and `orders`), enabling full data lineage auditing and replayability whenever transformation rules evolve.

---

## 2. Running the Smoke Pipeline & Staging Projection

### Step 1: Ingest a sample Webhook event into LocalStack & MinIO Bronze
```bash
python3 scripts/smoke_local_pipeline.py --status delivered --minio
```
This script emits a signed GHN webhook event, pushes it through LocalStack SQS FIFO into the Processor, writes simultaneously to DynamoDB and MinIO Bronze, and replays the exact same message to prove deduplication (`duplicate = 1`).

### Step 2: Project Bronze events into `bronze_staging.normalized_orders`
```bash
python3 scripts/project_bronze_to_staging.py --date $(date -u +%F)
```

**Under the hood, the projector executes 4 steps:**
1. Queries new metadata rows from `iceberg.bronze_staging.ghn_events` and loads each JSON object via `raw_uri`.
2. Runs data quality checks (`src/glue/lib/quality.py`); malformed rows are routed safely into `iceberg.bronze_staging.quarantine_records` instead of failing the batch.
3. Reuses `_compute_delivery_attempt()` and `PHASE_RANK` from `transformer.py` to compute `delivery_attempt`, `phase_rank`, `lead_time_hours`, and exact `Decimal` monetary fields.
4. Executes an idempotent `MERGE INTO iceberg.bronze_staging.normalized_orders ON t.event_id = s.event_id`.
