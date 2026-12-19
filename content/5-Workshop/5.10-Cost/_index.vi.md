---
title: "Ước Tính Chi Phí Hệ Thống (~$40/tháng)"
menuTitle: "Chi Phí (~$40/tháng)"
date: 2024-10-01
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

## 1. Bảng Chi Phí Dự Kiến Hàng Tháng (Tải 30.000 Đơn/Ngày)

| Dịch vụ AWS | Quy cách & Tải dự kiến | Chi phí / tháng (USD) |
|-------------|------------------------|-----------------------|
| **API Gateway + Lambda** | Webhook Receiver (~100k req/tháng) + Processor + Reconciler | ~$1.20 |
| **SQS FIFO + DLQ** | Hàng đợi đảm bảo thứ tự theo `order_code` | ~$0.40 |
| **Amazon S3** | 10 GB Raw (chuyển Glacier sau 30 ngày) + 20 GB Silver/Gold Iceberg | ~$1.20 |
| **Amazon DynamoDB** | On-demand (~1 triệu write + 2 triệu read/tháng) | ~$2.50 |
| **Amazon Athena v3 Serverless (Lakehouse)** | `MERGE INTO` 24 lần/ngày (~50 MB scan/lần) + truy vấn BI | **~$1.50** |
| **Amazon QuickSight** | 1 Author + Reader sessions | ~$29.00 |
| **KMS, CloudWatch, Secrets Manager** | Key rotation, log retention 14 ngày, AWS Budgets alert | ~$4.50 |
| **Tổng cộng** | **Toàn bộ nền tảng End-to-End có Dashboard BI** | **~$40.30 / tháng** |

---

## 2. Năm Kỹ Thuật Tối Ưu Chi Phí Đã Áp Dụng

1. **Athena v3 Serverless thay Glue PySpark (ADR 005):** Giảm chi phí compute tầng Lakehouse từ `$30–$60/tháng` xuống **~$1.50/tháng** (tiết kiệm > 90%).
2. **Rolling Partition Pruning (`14 ngày`) & Workgroup Cutoff (`10 GB`):** Đảm bảo mỗi lần `MERGE INTO` chỉ quét dữ liệu trong cửa sổ 14 ngày (~50 MB) và chặn truy vấn quét nhầm toàn bộ bảng.
3. **Không dùng NAT Gateway hay Firehose:** Thiết kế Serverless hoàn toàn, triển khai không tốn phí cố định theo giờ của NAT Gateway (`~$32/tháng`).
4. **S3 Lifecycle Policy:** Chuyển `S3 Raw` sang Glacier sau 30 ngày và tự động xóa sau 365 ngày; cắt buffer `bronze_staging` sau 7 ngày.
5. **AWS Budgets Alert ở ngưỡng 80%:** Bảo vệ hoàn toàn hạn mức `$200` credit cho 3 tháng thực tập.

---

## 3. Minh Chứng Chi Phí Thực Tế Trên AWS Staging & AWS Credits

Trong suốt quá trình triển khai, kiểm thử và demo trên AWS Staging (`6.68K` webhook invocations, `3.901` đơn hàng của 8 shop, Athena v3 Iceberg và QuickSight — dự toán chuẩn tải production `30.000` đơn/ngày khoảng `~$40.30/tháng` theo [AWS Pricing Calculator](https://calculator.aws/) cho Region `ap-southeast-1`), toàn bộ hệ thống chạy gọn trong gói **$200.00 AWS Credits**:

- **Tổng hạn mức Credit:** `$200.00`
- **Chi phí ước tính thực tế toàn đợt triển khai & Demo:** **`$1.24`** (còn lại **`$198.76`**)
- **Tổng tiền thực trả trên Cost Explorer (19 dịch vụ AWS):** **`$0.00`**

![AWS Credits Summary ($1.24 Ước Tính / Còn $198.76)](/images/5-Workshop/aws-console-cleanup-credits.jpg)
*Hình 1: Màn hình AWS Credits xác nhận chỉ tiêu tốn `$1.24` ước tính trên tổng `$200.00` credit khả dụng.*

![AWS Cost Explorer ($0.00 Net Cost)](/images/5-Workshop/aws-console-cleanup-billing.png)
*Hình 2: Màn hình AWS Cost Explorer (`2026-12-01` – `2026-12-18`) xác nhận chi phí thực trả `$0.00` trên 19 dịch vụ.*
