---
title: "Worklog Tuần 11"
date: 2026-12-18
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Hoàn thiện tích hợp hệ thống toàn diện cho bài Workshop nhóm (**GHN Logistics Analytics Platform**): Kết nối thông suốt từ Webhook Receiver -> SQS FIFO -> Lambda Processor -> DynamoDB & S3 Bronze Parquet -> Athena Iceberg Silver/Gold.
* Tìm hiểu và áp dụng cơ chế mã hóa dữ liệu với **AWS Key Management Service (AWS KMS)** (mã hóa khi lưu trữ và khi truyền tải).
* Thiết lập tiêu chuẩn kiểm định chất lượng dữ liệu (**Data Quality**) với **AWS Glue Data Quality** (ngôn ngữ quy tắc DQDL).
* Nắm vững các nguyên tắc quản trị chi phí đám mây (**FinOps / Cloud Cost Optimization**) cho toàn bộ hạ tầng Data Platform của Workshop.

---

### Các đề mục công việc triển khai trong tuần:

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung công việc & Kế hoạch thực hiện | Sản phẩm / Kết quả đạt được |
| :---: | :--- | :--- | :--- |
| **Thứ 6** | **Tích hợp End-to-End Pipeline Workshop** | • Kết nối toàn bộ các module của 5 thành viên trong nhóm: Bắn webhook mô phỏng -> Message qua SQS FIFO -> Processor ghi vào DynamoDB và S3 Bronze -> Athena v3 MERGE cập nhật Iceberg Silver/Gold.<br>• Kiểm thử luồng dữ liệu thông suốt, đo lường độ trễ từ lúc nhận webhook tới khi dữ liệu sẵn sàng tra cứu (< 1 giây). | • Toàn bộ đường ống dữ liệu Workshop vận hành đồng bộ. |
| **Thứ 7** | **Mã hóa dữ liệu với AWS KMS** | • **Mã hóa khi lưu trữ (Encryption at Rest):** Tìm hiểu SSE-S3 vs SSE-KMS (Customer Managed Keys - CMK); cấu hình mã hóa cho S3 Buckets và DynamoDB Table.<br>• **Mã hóa khi truyền tải (Encryption in Transit):** Bắt buộc giao thức HTTPS / TLS 1.2+ thông qua Bucket Policy với điều kiện `aws:SecureTransport = true`. | • [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)<br>• Cấu hình bảo mật mã hóa cho hệ thống. |
| **Thứ 2** | **Kiểm định chất lượng dữ liệu (Data Quality)** | • **Khái niệm Data Quality:** Dữ liệu sai lệch, thiếu khuyết (Null) hoặc trùng lặp sẽ làm hỏng báo cáo BI.<br>• **AWS Glue Data Quality:** Sử dụng ngôn ngữ quy tắc DQDL (Data Quality Definition Language) để định nghĩa các assertion kiểm tra: `Completeness "order_code" = 1.0`, `IsUnique "event_id"`, `ColumnValues "shipping_fee" >= 0`.<br>• Tự động kích hoạt cảnh báo nếu điểm chất lượng dữ liệu dưới ngưỡng cho phép. | • [AWS Glue Data Quality Guide](https://docs.aws.amazon.com/glue/latest/dg/glue-data-quality.html)<br>• Bộ quy tắc DQDL cho pipeline đơn hàng. |
| **Thứ 3** | **Chiến lược FinOps & Tối ưu chi phí** | • **Giám sát ngân sách:** Thiết lập **AWS Budgets** gửi email cảnh báo khi chi phí vượt hạn mức dự tính.<br>• **Tối ưu hóa chi phí cho Workshop:**<br>&emsp; + S3: Dùng Parquet nén Snappy + Partitioning + Lifecycle Rules chuyển sang Glacier sau 90 ngày.<br>&emsp; + DynamoDB: Sử dụng On-Demand Capacity Mode để chỉ trả tiền theo lượng request thực tế, 0 chi phí duy trì cố định.<br>&emsp; + Athena: Enforce per-query scan limits trong Workgroup. | • [AWS Well-Architected: Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)<br>• Bảng tính toán chi phí vận hành Workshop. |
| **Thứ 4** | **Kiểm thử tải & Xử lý sự cố (Chaos Test)** | • Phối hợp cùng Member 5 thực hiện các kịch bản kiểm thử tải: Bắn hàng ngàn đơn hàng mô phỏng đồng thời để xác nhận hệ thống không bị nghẽn (throttle).<br>• Rà soát CloudWatch Alarms và cấu hình SQS Dead-Letter Queue (DLQ). | • Báo cáo kết quả kiểm thử tải ổn định. |
| **Thứ 5** | **Tổng kết tuần & Chuẩn bị Tuần 12** | • Họp nhóm tổng kết: Hoàn thành 100% mục tiêu kỹ thuật của bài Workshop.<br>• Chuẩn bị bước vào Tuần 12 để hoàn thiện Báo cáo thực tập (Internship Report) và bảo vệ đồ án. | • Kế hoạch hoàn thiện báo cáo thực tập Tuần 12. |

---

### Kết quả & Năng lực đạt được sau tuần 11:

1. **Vận hành hệ thống dữ liệu hoàn chỉnh:** Toàn bộ kiến trúc GHN Logistics Analytics Platform hoạt động trơn tru từ khâu tiếp nhận, xử lý thời gian thực, lưu trữ Lakehouse cho tới bảng điều khiển phân tích.
2. **Nâng cao tiêu chuẩn an toàn & chất lượng:** Làm chủ kỹ năng mã hóa dữ liệu với KMS, kiểm định chất lượng dữ liệu tự động với Glue Data Quality và tối ưu hóa chi phí theo tiêu chuẩn FinOps.
