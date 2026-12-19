---
title: "Worklog Tuần 11"
date: 2026-12-18
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11 (14/12/2026 - 18/12/2026 | Trạng thái: Đã hoàn thành):

* Hoàn thiện tích hợp hệ thống toàn diện cho bài Workshop nhóm (**GHN Logistics Analytics Platform**): Kết nối thông suốt từ Webhook Receiver -> SQS FIFO -> Lambda Processor -> DynamoDB & S3 Bronze Parquet -> Athena Iceberg Silver/Gold.
* Học và áp dụng cơ chế mã hóa dữ liệu với **AWS Key Management Service (AWS KMS)** (mã hóa khi lưu trữ và khi truyền tải).
* Thiết lập tiêu chuẩn kiểm định chất lượng dữ liệu (**Data Quality**) với **AWS Glue Data Quality** (ngôn ngữ quy tắc DQDL).
* Thực hiện kiểm thử tải (Chaos Test) và áp dụng các nguyên tắc quản trị chi phí đám mây (**FinOps / Cloud Cost Optimization**) cho toàn bộ hạ tầng Workshop.

---

### Các đề mục công việc triển khai trong tuần (Lịch học: Thứ 2 - Thứ 4 - Thứ 6):

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung công việc & Kế hoạch thực hiện | Sản phẩm / Kết quả đạt được |
| :---: | :--- | :--- | :--- |
| **Thứ 2**<br>(14/12) | **Tích hợp End-to-End Pipeline & Mã hóa AWS KMS** | • **Tích hợp 5 domain của nhóm:** Kết nối luồng Webhook mô phỏng -> SQS FIFO -> Lambda Processor ghi DynamoDB & S3 Bronze -> Athena v3 `MERGE INTO` cập nhật Iceberg Silver/Gold; xác nhận độ trễ từ lúc nhận webhook tới khi sẵn sàng tra cứu dưới 1 giây.<br>• **Mã hóa dữ liệu với AWS KMS:** Phân biệt SSE-S3 vs SSE-KMS (Customer Managed Keys - CMK); cấu hình mã hóa Encryption at Rest cho S3/DynamoDB và bắt buộc HTTPS/TLS 1.2+ (`aws:SecureTransport = true`) qua Bucket Policy. | • Đường ống dữ liệu Workshop vận hành đồng bộ End-to-End.<br>• [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |
| **Thứ 4**<br>(16/12) | **Kiểm định Chất lượng Dữ liệu (Data Quality) & Chiến lược FinOps** | • **AWS Glue Data Quality (DQDL):** Định nghĩa các quy tắc kiểm định tự động: `Completeness "order_code" = 1.0`, `IsUnique "event_id"`, `ColumnValues "shipping_fee" >= 0` và cấu hình cảnh báo khi điểm chất lượng giảm.<br>• **FinOps & Tối ưu chi phí:** Thiết lập **AWS Budgets** cảnh báo ngưỡng 80%; tối ưu S3 bằng Parquet nén Snappy + Partitioning + Lifecycle Rules; sử dụng DynamoDB On-Demand và giới hạn dung lượng quét mỗi truy vấn trên Athena Workgroup (`10 GB`). | • Bộ quy tắc DQDL cho pipeline đơn hàng.<br>• [AWS Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)<br>• Bảng dự toán chi phí vận hành (~$40/tháng) |
| **Thứ 6**<br>(18/12) | **Deploy AWS Cloud (17/12), Quay Video Demo & Hoàn thiện Nộp Workshop** | • **Deploy AWS Cloud (17/12/2026) & Chaos Test:** Triển khai thành công toàn bộ 5 stacks AWS CDK lên AWS Cloud (`CREATE_COMPLETE`), kiểm chứng 6 kịch bản Chaos Test (`TC-01` đến `TC-06`), CloudWatch Alarms (12/12 `OK`) và SQS DLQ (0 lỗi).<br>• **Quay Video Demo & Bộ ảnh Minh chứng:** Quay hoàn chỉnh **Video Demo End-to-End**, chụp đầy đủ ảnh minh chứng AWS Console (CloudFormation, SQS FIFO, DynamoDB, Step Functions, Athena v3 Iceberg, CloudWatch, QuickSight), hoàn thiện sơ đồ kiến trúc và đồng bộ 11 chương Workshop sẵn sàng nộp hạn chót 20/12/2026. | • 5 stacks AWS CDK vận hành thực tế trên AWS Cloud.<br>• Video Demo End-to-End, bộ ảnh AWS Console và website báo cáo hoàn chỉnh sẵn sàng nộp bài. |

---

### Kết quả & Năng lực đạt được sau tuần 11:

1. **Vận hành hệ thống dữ liệu hoàn chỉnh:** Toàn bộ kiến trúc GHN Logistics Analytics Platform hoạt động trơn tru từ khâu tiếp nhận, phục vụ thời gian thực, lưu trữ Lakehouse cho tới bảng điều khiển phân tích.
2. **Nâng cao tiêu chuẩn an toàn & chất lượng:** Làm chủ kỹ năng mã hóa dữ liệu với KMS, kiểm định chất lượng dữ liệu tự động với Glue Data Quality và tối ưu hóa chi phí theo chuẩn FinOps.
3. **Hoàn thiện chứng nhận AWS Skill Builder:** Lưu trữ đầy đủ chứng nhận các khóa học trực tuyến thuộc **Data Engineer Learning Plan** tại [Skill Builder (DE Learning Plan) — Certificates (Google Drive)](https://drive.google.com/drive/folders/1gv_LUholWrmcCkfjnFeojdfrbCGuyN_b).
