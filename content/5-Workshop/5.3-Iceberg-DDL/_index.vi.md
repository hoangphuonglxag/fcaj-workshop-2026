---
title: "Khởi Tạo Lakehouse & Bảng Apache Iceberg (DDL)"
menuTitle: "Iceberg DDL & Catalog"
date: 2024-10-01
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

## 1. Kiến Trúc Bảng Theo Mô Hình Medallion

Hệ thống Lakehouse sử dụng 2 schema chính (`bronze_staging` và `ghn_analytics`) với phân vùng theo ngày (`days(created_date)`) và bucketing (`bucket(order_code, 16)`) nhằm tối ưu Partition Pruning cho Athena v3 / Trino:

| Schema & Bảng | Tầng | Mục đích & Chiến lược phân vùng |
|---------------|------|----------------------------------|
| `bronze_staging.ghn_events` | Bronze Metadata | Lưu metadata bất biến của mọi sự kiện nhận được cùng cột cuối `raw_uri` trỏ tới JSON gốc |
| `bronze_staging.normalized_orders` | Bronze Staging | Dữ liệu phẳng đã ép kiểu chuẩn (`timestamp`, `date`, `decimal`), bổ sung `delivery_attempt`, `phase_rank`, `lead_time_hours` |
| `bronze_staging.quarantine_records` | Quarantine | Cách ly mọi bản ghi lỗi kiểu dữ liệu hoặc vi phạm luật chất lượng kèm `failed_rules` và `raw_uri` |
| `ghn_analytics.order_events` | Silver (Log) | Nhật ký chuyển trạng thái append-only, duy nhất theo `(order_code, status, updated_at, created_date)` |
| `ghn_analytics.orders` | Silver (Current) | Đúng 1 dòng trạng thái hiện hành chuẩn nhất cho mỗi `(order_code, created_date)` |
| `ghn_analytics.delivery_kpis` | Gold (KPI) | Tổng hợp KPI theo ngày (`total_orders`, `delivered_orders`, `returned_orders`, `avg_lead_time_hours`, `total_cod_amount`), 0 cột PII |
| `ghn_analytics.dim_shops / dim_provinces / dim_services` | Star Schema | Các bảng chiều (Dimensions) đồng bộ idempotent qua `scripts/sync_dimensions.py` |

---

## 2. Khởi Tạo Tự Động Qua Script `init_lakehouse_local.py`

Chạy script khởi tạo bảng Iceberg trên Trino local (đọc từ `sql/06_create_local_lakehouse.sql` và tự động `ALTER TABLE` nâng cấp schema an toàn khi có cột mới):

```bash
python3 scripts/init_lakehouse_local.py
python3 scripts/sync_dimensions.py --target local
```

**Kết quả kỳ vọng:**
```text
[PASS] Local Iceberg schemas and tables initialized
  bronze_staging.ghn_events
  bronze_staging.normalized_orders
  bronze_staging.quarantine_records
  ghn_analytics.delivery_kpis
  ghn_analytics.order_events
  ghn_analytics.orders
```
