---
title: "Tầng Silver & Two-Level State Machine (MERGE INTO)"
menuTitle: "Silver & MERGE INTO"
date: 2024-10-01
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

## 1. Bốn Bài Toán Kỹ Thuật Đã Giải Quyết Ở Tầng Silver

1. **Bảo vệ trạng thái kết thúc & vòng lặp giao lại:** Chỉ 7 nhóm trạng thái (`delivered`, `returned`, `cancel`/`cancelled`, `exception`, `lost`, `damage`, `scrap`) có `is_terminal = true`. Trạng thái `delivery_fail` **không phải terminal**, nhờ đó lần giao lại (`delivery_attempt = 2`) vẫn ghi đè hợp lệ lên lần giao lỗi (`delivery_attempt = 1`).
2. **Pre-deduplication chống clock-skew bằng Window Function `ROW_NUMBER()`:**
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
3. **Chống lỗi cardinality của Iceberg `MERGE` ngoài cửa sổ 5 phút SQS FIFO:** Ở bảng `silver.order_events` (`sql/02_merge_order_events.sql`), câu lệnh gom nhóm theo đúng khóa nghiệp vụ `GROUP BY order_code, status, updated_at, created_date` (chọn `min(event_id)`), đảm bảo 1 dòng đích chỉ khớp tối đa 1 dòng nguồn.
4. **Giữ nguyên dữ liệu enrichment bằng `COALESCE` & Bảo vệ bản ghi `REDACTED`:** Khi webhook cập nhật trạng thái bị thiếu `weight` hoặc `cod_amount`, `COALESCE(source.weight, target.weight)` giữ nguyên giá trị đã biết; đồng thời điều kiện `COALESCE(target.is_redacted, false) = false` bảo vệ tuyệt đối các đơn đã thực thi quyền xóa PII.

---

## 2. Trích Đoạn SQL `MERGE INTO` Chuẩn (`sql/03_merge_orders.sql`)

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
