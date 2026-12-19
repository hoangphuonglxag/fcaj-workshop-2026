---
title: "Silver Layer & Two-Level State Machine (MERGE INTO)"
menuTitle: "Silver & MERGE INTO"
date: 2024-10-01
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

## 1. Four Core Engineering Challenges Solved in Silver

1. **Terminal Immunity & Valid Retry Loops:** Only the 7 terminal states (`delivered`, `returned`, `cancel`/`cancelled`, `exception`, `lost`, `damage`, `scrap`) set `is_terminal = true`. Because `delivery_fail` is non-terminal, subsequent delivery attempts (`delivery_attempt = 2`) validly supersede failed attempts (`delivery_attempt = 1`).
2. **Clock-Skew Resistant Pre-Deduplication via `ROW_NUMBER()`:**
   ```sql
   ROW_NUMBER() OVER (
       PARTITION BY order_code, created_date
       ORDER BY
           is_terminal DESC,
           CASE WHEN is_terminal THEN ingest_time END ASC NULLS LAST,
           delivery_attempt DESC,
           phase_rank DESC,
           updated_at DESC
   ) AS rn
   ```
3. **Preventing Iceberg `MERGE` Cardinality Errors:** When duplicate webhooks arrive outside SQS FIFO's 5-minute window, `sql/02_merge_order_events.sql` groups by `(order_code, status, updated_at, created_date)` using `min(event_id)` so each target row matches at most one source row.
4. **Preserving Enrichment with `COALESCE` & Protecting `REDACTED` Rows:** Partial webhook updates preserve previously known `weight`/`cod_amount` via `COALESCE`, while `COALESCE(target.is_redacted, false) = false` prevents redacted PII from ever being overwritten.

---

## 2. Production `MERGE INTO` SQL (`sql/03_merge_orders.sql`)

```sql
MERGE INTO iceberg.ghn_analytics.orders AS target
USING (
    SELECT ...
    FROM (
        SELECT enriched.*,
            ROW_NUMBER() OVER (
                PARTITION BY order_code, created_date
                ORDER BY
                    is_terminal DESC,
                    CASE WHEN is_terminal THEN ingest_time END ASC NULLS LAST,
                    delivery_attempt DESC,
                    phase_rank DESC,
                    updated_at DESC
            ) AS rn
        FROM (...) enriched
    )
    WHERE rn = 1
) AS source
ON target.created_date = source.created_date
   AND target.order_code = source.order_code
WHEN MATCHED AND (
    COALESCE(target.is_redacted, false) = false AND target.is_terminal = false AND (
        source.is_terminal = true OR
        source.delivery_attempt > target.delivery_attempt OR
        (source.delivery_attempt = target.delivery_attempt AND (
            source.phase_rank > target.phase_rank OR
            (source.phase_rank = target.phase_rank AND source.updated_at > target.updated_at)
        ))
    )
) THEN
    UPDATE SET
        status = source.status,
        is_terminal = source.is_terminal,
        delivery_attempt = source.delivery_attempt,
        phase_rank = source.phase_rank,
        weight = COALESCE(source.weight, target.weight),
        cod_amount = COALESCE(source.cod_amount, target.cod_amount),
        ingested_at = current_timestamp
WHEN NOT MATCHED THEN
    INSERT (...);
```
