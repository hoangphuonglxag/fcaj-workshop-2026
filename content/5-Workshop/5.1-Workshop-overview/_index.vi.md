---
title: "Tổng Quan Kiến Trúc & ADR 005"
menuTitle: "Tổng Quan & ADR 005"
date: 2024-10-01
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## 1. Bối Cảnh & Vai Trò Của Module 03 (Data Lakehouse)

Trong dự án **GHN Logistics Analytics Platform** ([aws-workshop](https://github.com/nguyendinhtanloc-Org/aws-workshop/)), dữ liệu vận đơn có 3 đặc điểm khó:
- **Quy mô:** ~30.000 đơn/ngày (~1.250 bản ghi/giờ), 60.000–90.000 đơn đang mở đồng thời.
- **Dữ liệu có biến đổi trạng thái (Mutable):** Mỗi đơn chuyển qua 5–7 trạng thái trước khi kết thúc, nên cần khả năng **ACID Upsert theo từng dòng (`MERGE INTO`)** thay vì chỉ ghi file Parquet thuần.
- **Sự kiện đến lệch thứ tự (Out-of-Order & Clock Skew):** Webhook có thể đến muộn hoặc lặp lại ngoài cửa sổ 5 phút của SQS FIFO.

Với vai trò **Member 3 – Data Lakehouse & Athena Iceberg Engineer**, tôi phụ trách toàn bộ tầng **Medallion Lakehouse** trên chuẩn bảng mở **Apache Iceberg**: chuyển hóa dữ liệu từ **Bronze** → **Bronze Staging** → **Silver** (`order_events`, `orders`) → **Gold** (`delivery_kpis`, `shop_daily_kpis`, `route_kpis`).

![Kiến trúc AWS — GHN Logistics Analytics Platform](/images/5-Workshop/aws-architecture.png)
*Hình 1: Kiến trúc Tổng thể Serverless Dual-Path Data Lakehouse trên AWS (`ap-southeast-1`) — [Tải file sơ đồ draw.io (.xml)](/files/aws-architecture.drawio.xml)*

---

## 2. Quyết Định Kiến Trúc ADR 005: Tại Sao Chọn Athena v3 Serverless Iceberg Thay Cho Glue PySpark?

| Tiêu chí | AWS Glue 5.0 PySpark (Định kỳ) | Amazon Athena Engine v3 + Apache Iceberg (Đã chọn) |
|----------|-------------------------------|----------------------------------------------------|
| **Cơ chế tính phí** | Tính theo DPU-giờ (tối thiểu 2 DPUs + thời gian khởi động 2–3 phút) | Tính theo dữ liệu quét (`$5.00 / TB`), kết hợp Partition Pruning |
| **Chi phí ước tính (30k đơn/ngày)** | `$30 – $60 / tháng` | **`< $2.00 / tháng`** (tiết kiệm > 90% chi phí compute) |
| **Cold-start** | 2 – 3 phút mỗi lần bật cụm Spark | **0 giây** (Serverless SQL ngay lập tức) |
| **Tương thích Local Dev** | Phải dựng cụm Spark cục bộ nặng nề | Dùng **Trino 435** trên Docker khớp cú pháp 100% với Athena v3 |
| **Hỗ trợ ACID & Maintenance** | Hỗ trợ | Hỗ trợ đầy đủ `MERGE INTO`, `UPDATE`, `OPTIMIZE BIN_PACK`, `VACUUM` |

---

## 3. Danh Sách Mã Nguồn Sở Hữu (Member 3)

- **SQL DDL/DML/Maintenance (`sql/`):** `01_create_iceberg_tables.sql`, `02_merge_order_events.sql`, `03_merge_orders.sql`, `04_maintenance.sql`, `06_create_local_lakehouse.sql`, `07_refresh_gold_kpis.sql`, `09_refresh_shop_daily_kpis.sql`, `10_refresh_route_kpis.sql`.
- **Runtime & Scripts:** `src/shared/trino_client.py`, `src/lambda/processor/bronze.py`, `scripts/init_lakehouse_local.py`, `scripts/project_bronze_to_staging.py`, `scripts/run_lakehouse_local.py`, `scripts/demo_lakehouse_dataset.py`, `scripts/validate_lakehouse.py`.
- **Hạ tầng AWS CDK & Kiểm thử:** `cdk/stacks/analytics_stack.py`, `tests/test_lakehouse_projection.py`, `tests/test_analytics_stack.py`.
