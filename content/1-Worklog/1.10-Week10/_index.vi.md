---
title: "Worklog Tuần 10"
date: 2026-12-11
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10 (07/12/2026 - 11/12/2026 | Trạng thái: Kế hoạch dự kiến):

* Triển khai chuyên sâu module của **Member 2** trong bài Workshop nhóm: Xây dựng module chuẩn hóa `transformer.py` và máy trạng thái hai cấp chống ghi đè sai thứ tự trong `ddb_writer.py`.
* Chạy kiểm thử tự động toàn diện qua `run_tests.py` đạt kết quả 100% Passed (64/64 ca kiểm thử).
* Thực thi kịch bản demo trực quan `demo_member2_pipeline.py` chứng minh năng lực bảo vệ trạng thái kết thúc (Terminal Immunity) và hỗ trợ giao lại lần 2 trên DynamoDB.
* Học và áp dụng **AWS Lake Formation**: Quản trị dữ liệu tập trung, phân quyền chi tiết theo cấp bảng (Table-level), cấp cột (Column-level) và lọc theo dòng (Row-level).
* Chuẩn hóa hợp đồng dữ liệu Bronze Parquet Lakehouse và đóng gói `ProcessingStack` bằng AWS CDK.

---

### Các đề mục công việc triển khai trong tuần (Lịch học: Thứ 2 - Thứ 4 - Thứ 6):

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung công việc & Kế hoạch thực hiện | Sản phẩm / Kết quả đạt được |
| :---: | :--- | :--- | :--- |
| **Thứ 2**<br>(07/12) | **Data Model DynamoDB, Transformer & State Machine hai cấp** | • **Thiết kế bảng `Orders` & `transformer.py`:** Định nghĩa khóa chính `pk=ORDER#{code}`, `sk={created_date}`, cờ `is_terminal`, bộ đếm `delivery_attempt`; phân loại 7 trạng thái kết thúc và chuyển đổi số thực sang `Decimal` tương thích `boto3`.<br>• **Cài đặt `ddb_writer.py`:** Hiện thực hóa biểu thức điều kiện hai cấp (`ConditionExpression`) trên DynamoDB bảo vệ `is_terminal = true` và so sánh `delivery_attempt` / `phase_rank`; bản ghi trùng hoặc đến muộn trả về `DUPLICATE` (No-op) an toàn, không đẩy rác vào SQS DLQ. | • Mã nguồn `transformer.py` và `ddb_writer.py` hoàn thành. |
| **Thứ 4**<br>(09/12) | **Kiểm thử tự động, Demo trực quan & AWS Lake Formation** | • **Kiểm thử & Demo Member 2:** Chạy `python run_tests.py -v` vượt qua toàn bộ **64/64 ca kiểm thử (PASSED)**; chạy `scripts/demo_member2_pipeline.py` minh chứng 5 bước vòng đời đơn hàng và khả năng chặn tin nhắn cũ đến muộn.<br>• **Quản trị dữ liệu với AWS Lake Formation:** Nghiên cứu cơ chế cấp quyền tập trung trên S3 & Glue Data Catalog (`GRANT SELECT`), bảo mật cấp cột (ẩn dữ liệu PII nhạy cảm) và lọc cấp dòng theo chi nhánh. | • Báo cáo kiểm thử xanh 100% và log demo chi tiết.<br>• [AWS Lake Formation Guide](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html) |
| **Thứ 6**<br>(11/12) | **Bàn giao Hợp đồng Bronze Lakehouse & Đóng gói CDK Stack** | • **Chuẩn hóa Bronze Parquet:** Phối hợp với Member 3 chốt schema bàn giao đầy đủ `event_id`, `order_code`, `status`, `event_time`, `raw_uri` và phân vùng theo ngày `day(ingest_time)`.<br>• **Đóng gói `ProcessingStack` (AWS CDK):** Rà soát khai báo Lambda Processor, IAM Execution Role, SQS FIFO Event Source Mapping và DynamoDB Table; họp nhóm rà soát tiến độ Tuần 10. | • Schema Parquet chuẩn hóa giữa Serving và Lakehouse.<br>• `ProcessingStack` sẵn sàng tích hợp và deploy. |

---

### Kết quả & Năng lực đạt được sau tuần 10:

1. **Hoàn thiện module Serving đạt chuẩn chất lượng cao:** Giải quyết triệt để bài toán Out-of-Order Webhook bằng DynamoDB Conditional Writes, bảo đảm độ trễ phản hồi dưới 15 ms.
2. **Nắm vững tư duy quản trị dữ liệu lớn:** Hiểu rõ cách thiết lập chính sách phân quyền tập trung bằng AWS Lake Formation để bảo vệ dữ liệu nhạy cảm của doanh nghiệp.
