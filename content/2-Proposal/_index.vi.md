---
title: "Proposal - GHN Logistics Analytics Platform"
menuTitle: "Proposal (GHN Lakehouse)"
date: 2026-12-16
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

- **Đơn vị thực hiện:** Nhóm HelloWorld (5 thành viên — Nguyễn Tiến Đạt, Đinh Hoàng Phương, Nguyễn Đình Tấn Lộc, Nguyễn Vũ Minh, Võ Minh Khôi)
- **Thành viên báo cáo:** Đinh Hoàng Phương (Data Engineering – Member 2: Real-Time Serving & State Machine Engineer)
- **Vai trò hệ thống:** Nền tảng dữ liệu phía doanh nghiệp / đối tác tích hợp (Merchant Data Platform), kết nối dịch vụ vận chuyển Giao Hàng Nhanh (GHN)
- **Mã nguồn dự án:** [https://github.com/nguyendinhtanloc-Org/aws-workshop/](https://github.com/nguyendinhtanloc-Org/aws-workshop/)
- **Trạng thái:** Kiến trúc đã chốt, hoàn thiện kiểm thử Local Docker (Trino + MinIO + Iceberg REST + LocalStack) & đã triển khai AWS CDK lên môi trường AWS Cloud

---

## 1. Tóm Tắt Điều Hành (Executive Summary)

Hệ thống thu thập, xử lý thời gian thực và phân tích dữ liệu vận đơn **Giao Hàng Nhanh (GHN)** trên AWS bằng hai đường dữ liệu tách biệt:

| Tiêu chí | Đường phục vụ vận hành (Serving) | Đường phục vụ phân tích (Analytics Lakehouse) |
|----------|----------------------------------|-----------------------------------------------|
| **Nguồn chính** | Webhook (GHN đẩy sang) | Webhook + đối soát bù giờ hằng ngày (03:00) |
| **Lưu trữ phục vụ** | Amazon DynamoDB (tra cứu 1 đơn) | **Apache Iceberg trên S3** (Bronze → Staging → Silver → Gold) |
| **Engine xử lý** | AWS Lambda | **Amazon Athena Engine v3 Serverless** (`MERGE INTO`) |
| **Độ tươi dữ liệu** | `< 5 giây` | `<= 60 phút` |
| **Người dùng** | CSKH, Vận hành | BI / Phân tích (Amazon QuickSight) |

### Ba quyết định kiến trúc cốt lõi
1. **Webhook-first, polling chỉ để đối soát:** Polling toàn bộ 60.000–90.000 đơn mở mỗi 5 phút sẽ tạo 17–26 triệu API call/ngày (~200–300 call/giây) và chắc chắn bị GHN rate-limit (`429`). Do đó, hệ thống nhận Webhook làm luồng chính, còn Polling chỉ chạy 1 lần/ngày lúc `03:00` để bù các webhook bị rớt.
2. **Apache Iceberg + Athena v3 Serverless thay vì AWS Glue PySpark (ADR 005):** Đơn hàng đổi trạng thái 5–7 lần trong vòng đời nên cần upsert theo dòng. **Athena v3 `MERGE INTO`** serverless giải quyết trọn vẹn với chi phí **dưới $2/tháng**, thay vì bật cụm Glue Spark hằng giờ (`$30–$60/tháng`).
3. **Không ghi đè trạng thái đã kết thúc (Two-Level State Machine):** Đơn đã `delivered` (hoặc thuộc 7 nhóm terminal states) không bao giờ bị một event cũ đến muộn ghi đè, đồng thời vẫn cho phép vòng lặp giao lại hợp lệ (`delivery_attempt = 2`).

Chi phí ước tính toàn hệ thống: **~$40/tháng**, nằm gọn trong hạn mức credit `$200` cho 3 tháng.

---

## 2. Bối Cảnh & Vấn Đề Cần Giải Quyết

Ba đặc điểm của dữ liệu vận đơn GHN quyết định toàn bộ kiến trúc:
- **Quy mô:** ~30.000 đơn/ngày, 60.000–90.000 đơn đang mở tại mọi thời điểm.
- **Biến động trạng thái (Mutable):** Mỗi đơn chuyển qua 5–7 trạng thái (`ready_to_pick` → `picking` → `storing` → `delivering` → `delivered`), không phải dữ liệu append-only thuần.
- **API không hỗ trợ list-orders:** Phải biết `order_code` mới gọi được chi tiết đơn, nên danh sách đơn đang mở (Watchlist) phải được quản lý như một **state của pipeline** trên DynamoDB.

---

## 3. Mục Tiêu & Phạm Vi

### Mục tiêu
- Thu thập **100% sự kiện trạng thái** của mỗi đơn hàng, kể cả khi webhook bị rớt mạng.
- Tra cứu trạng thái 1 đơn hàng trên DynamoDB trong **`< 15 ms`**.
- Cập nhật báo cáo KPI vận hành (FADR, Return Rate, OTDR, Lead Time) trong **`<= 60 phút`**.
- Tuân thủ **Luật Bảo vệ Dữ liệu Cá nhân 91/2025/QH15**: tầng BI không nhìn thấy PII thô (sử dụng View che mờ `orders_masked` và quy trình `REDACTED`).

### Ngoài phạm vi (Out-of-Scope)
- Không quản lý danh mục sản phẩm, tồn kho, đối soát tiền mặt.
- Không thay thế hệ thống OMS nội bộ của doanh nghiệp.

---

## 4. Kiến Trúc Tổng Thể (5 Modules)

![Kiến trúc Tổng thể GHN Logistics Analytics Platform trên AWS](/images/5-Workshop/aws-architecture.png)
*Hình 1: Kiến trúc Tổng thể Serverless Dual-Path — GHN Logistics Analytics Platform trên AWS (`ap-southeast-1`) — [Tải file sơ đồ draw.io (.xml)](/files/aws-architecture.drawio.xml)*

![Kiến trúc Chi tiết Medallion Data Lakehouse trên Apache Iceberg](/images/2-Proposal/ghn_lakehouse_medallion.svg)
*Hình 2: Kiến trúc Chi tiết Medallion Data Lakehouse trên Apache Iceberg*

### Tầng dữ liệu & Nguồn sự thật (Single Source of Truth)

| Tầng | Lưu trữ | Vai trò nguồn sự thật | Thời gian lưu giữ |
|------|---------|-----------------------|-------------------|
| **Raw** | S3 `raw/` | Sao lưu nguyên bản mọi payload Webhook/API | 30 ngày Standard → Glacier, hết hạn 365 ngày |
| **Bronze & Staging** | S3 `bronze_staging/` (JSON + Iceberg) | Dữ liệu đầu vào chuẩn hóa & bảng cách ly lỗi `quarantine_records` | Rolling buffer 7–30 ngày |
| **Silver** | Iceberg `ghn_analytics.orders` & `order_events` | Trạng thái hiện hành + nhật ký chuyển trạng thái bất biến | Không giới hạn |
| **Gold** | Iceberg `ghn_analytics.delivery_kpis`, `shop_daily_kpis`, `route_kpis` | KPI vận hành tổng hợp (0 cột PII) | Không giới hạn |
| **Serving** | DynamoDB (`orders`, `watchlist`, `state`) | Tra cứu điểm 1 đơn (`< 15 ms`) & khóa phân tán | Không giới hạn |
| **Lỗi (DLQ)** | SQS DLQ | Lưu mọi bản ghi malformed để replay qua `replay_dlq.py` | 14 ngày |

---

## 5. Thiết Kế Cốt Lõi: Real-Time Serving & Two-Level State Machine (Phần Phụ Trách Member 2)

Thứ tự ưu tiên chống lệch đồng hồ (clock skew) và chống event cũ ghi đè được thiết kế trong module **Member 2** trên DynamoDB (`transformer.py`, `ddb_writer.py`) và đồng bộ nhất quán sang tầng Apache Iceberg (`sql/03_merge_orders.sql`):

```text
is_terminal DESC > delivery_attempt DESC > phase_rank DESC > updated_at DESC
```

1. **Trạng thái kết thúc là bất biến (Terminal Immunity):** 7 trạng thái terminal (`delivered`, `returned`, `cancelled`, `lost`, `damage`, `scrap`, `exception`) được bảo vệ bằng DynamoDB `ConditionExpression` (`is_terminal = true`), không bao giờ bị ghi đè bởi sự kiện cũ đến muộn.
2. **Đếm số lượt giao (`delivery_attempt`):** Tính trực tiếp từ mảng `log` lịch sử (`1 + số lần delivery_fail trước đó`). Nhờ `delivery_fail` không phải terminal state, lần giao lại (`attempt = 2`) ghi đè hợp lệ lên lần giao lỗi (`attempt = 1`).
3. **Idempotent Serving (`< 15 ms`) & Bronze Handoff:** Các bản ghi trùng lặp hoặc đến muộn trả về `DUPLICATE` (no-op) an toàn, không đẩy rác vào SQS DLQ; đồng thời chuẩn hóa schema và xuất dữ liệu sang tầng Bronze Parquet bàn giao cho Lakehouse.

---

## 6. Bảo Mật, Kiểm Thử & Ước Tính Chi Phí

### Bảo mật & Tuân thủ Luật 91/2025/QH15
- **Mã hóa at-rest:** S3 Raw/Curated dùng AWS KMS CMK (có key rotation); DynamoDB và SQS dùng AWS-managed KMS.
- **Masking ở tầng BI:** View `ghn_analytics.orders_masked` che mờ `to_phone` (`090*****89`) và `to_name` (`N***`).
- **Right to be Forgotten:** Script `scripts/redact_order.py` cập nhật PII sang `'REDACTED'` đồng bộ trên cả DynamoDB và Iceberg `silver.orders`.

### Kiểm thử tự động
- **69/69 Unit Tests** pass 100% không cần mạng (`python3 run_tests.py`).
- **6 kịch bản Chaos Tests (`TC-01` → `TC-06`)** chạy trên Docker Harness (Trino 435 + MinIO + Iceberg REST + LocalStack) kiểm chứng FIFO sequencing, giao lại lần 2, chống out-of-order stale, idempotent event log, bung mảng `log` và Athena/Trino SQL parity.

### Ước tính chi phí hàng tháng

| Dịch vụ AWS | Quy cách & tải dự kiến | Chi phí / tháng (USD) |
|-------------|------------------------|-----------------------|
| **API Gateway + Lambda** | Webhook Receiver (~100k req/tháng) + Processor + Reconciler | ~$1.20 |
| **SQS FIFO + DLQ** | Hàng đợi đảm bảo thứ tự theo `order_code` | ~$0.40 |
| **Amazon S3** | 10 GB Raw (Glacier) + 20 GB Silver/Gold Iceberg | ~$1.20 |
| **Amazon DynamoDB** | On-demand (~1M writes + 2M reads/tháng) | ~$2.50 |
| **Amazon Athena v3 Serverless** | `MERGE INTO` 24 lần/ngày (~50 MB scan/lần) + truy vấn BI | ~$1.50 |
| **Amazon QuickSight** | 1 Author + Reader sessions | ~$29.00 |
| **KMS, CloudWatch, Secrets Manager** | Key rotation, log retention 14 ngày, budget alerts | ~$4.50 |
| **Tổng cộng** | **Toàn bộ nền tảng End-to-End** | **~$40.30 / tháng** |

---

## References

- [GitHub Repository: GHN Logistics Analytics Platform](https://github.com/nguyendinhtanloc-Org/aws-workshop/)
- [Apache Iceberg Documentation](https://iceberg.apache.org/docs/latest/)
- [Amazon Athena Iceberg Tables Guide](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html)
- [AWS CDK Python Reference](https://docs.aws.amazon.com/cdk/api/v2/python/)
