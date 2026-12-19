---
title: "Luồng Bronze & Bronze Staging Projection"
menuTitle: "Bronze & Staging Projection"
date: 2024-10-01
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## 1. Tách Biệt Bronze Bất Biến Và Bronze Staging Có Thể Dựng Lại

Một nguyên tắc quan trọng trong thiết kế Lakehouse của dự án là **không bao giờ đánh mất dữ liệu gốc**:
- `src/lambda/processor/bronze.py` lưu nguyên bản JSON sự kiện vào `s3://warehouse/bronze_staging/raw/<event_date>_<ingest_time>_<event_id>.json` và ghi 1 dòng metadata vào `iceberg.bronze_staging.ghn_events` (chứa `raw_sha256` và `raw_uri`).
- Trường `raw_uri` được giữ xuyên suốt từ Bronze → Staging → Silver (`order_events`, `orders`) để truy vết nguồn gốc (Data Lineage) bất cứ lúc nào.

---

## 2. Nạp Dữ Liệu Mẫu & Chiếu Sang Bronze Staging

### Bước 1: Bắn sự kiện Webhook mẫu vào đường ống Local
```bash
python3 scripts/smoke_local_pipeline.py --status delivered --minio
```
Script này giả lập 1 webhook GHN, đẩy vào SQS FIFO LocalStack, chạy Lambda Processor ghi đồng thời sang DynamoDB và MinIO Bronze, sau đó bắn lặp lại bản tin trùng để kiểm chứng idempotency (`duplicate = 1`).

### Bước 2: Chạy `project_bronze_to_staging.py`
```bash
python3 scripts/project_bronze_to_staging.py --date $(date -u +%F)
```

**Bên dưới script thực hiện 4 việc:**
1. Đọc danh sách sự kiện mới từ `iceberg.bronze_staging.ghn_events` và tải JSON tương ứng theo `raw_uri` trên MinIO/S3.
2. Kiểm tra chất lượng dữ liệu (dùng thư viện `src/glue/lib/quality.py`); nếu bản ghi vi phạm schema hoặc sai giá trị, cách ly ngay vào `iceberg.bronze_staging.quarantine_records` mà không làm sập cả batch.
3. Tái sử dụng đúng hàm `_compute_delivery_attempt()` và bảng `PHASE_RANK` của `transformer.py` để tính `delivery_attempt`, `phase_rank`, `lead_time_hours` và ép kiểu tiền tệ sang `Decimal`.
4. Chạy lệnh `MERGE INTO iceberg.bronze_staging.normalized_orders ON t.event_id = s.event_id` đảm bảo chạy lại nhiều lần vẫn **idempotent**.
