---
title: "Worklog Tuần 10"
date: 2026-12-11
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Triển khai chuyên sâu module của **Member 2** trong bài Workshop nhóm: Xây dựng module chuẩn hóa `transformer.py` và cơ chế chống ghi đè trạng thái sai thứ tự trong `ddb_writer.py`.
* Chạy kiểm thử tự động toàn diện qua `run_tests.py` đạt kết quả 100% Passed (64/64 bài test).
* Thực thi kịch bản demo trực quan `demo_member2_pipeline.py` chứng minh năng lực bảo vệ trạng thái kết thúc (Terminal Immunity) và hỗ trợ giao lại lần 2 trên DynamoDB.
* Tìm hiểu và nghiên cứu áp dụng **AWS Lake Formation**: Quản trị dữ liệu tập trung, phân quyền dữ liệu chi tiết theo cấp bảng (Table-level), cấp cột (Column-level) và lọc theo dòng (Row-level data filtering).
* Chuẩn hóa cấu trúc siêu dữ liệu (Metadata) sự kiện bàn giao cho tầng Bronze Parquet Lakehouse của Member 3.

---

### Các đề mục công việc triển khai trong tuần:

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung công việc & Kế hoạch thực hiện | Sản phẩm / Kết quả đạt được |
| :---: | :--- | :--- | :--- |
| **Thứ 6** | **Thiết kế Data Model DynamoDB & Transformer** | • Định nghĩa cấu trúc Item trong bảng `Orders` trên DynamoDB: Khóa chính `pk=ORDER#{code}`, `sk={created_date}`, cờ `is_terminal`, và lượt giao `delivery_attempt`.<br>• Cài đặt module `src/lambda/processor/transformer.py`: Phân loại 7 trạng thái kết thúc (Terminal states), chuyển đổi toàn bộ số thực sang `Decimal` để tương thích `boto3`. | • Mã nguồn `transformer.py` hoàn thành. |
| **Thứ 7** | **Cài đặt State Machine hai cấp (ddb_writer.py)** | • Cài đặt biểu thức điều kiện hai cấp (Two-Level Condition Expression) trong DynamoDB: Bảo vệ trạng thái kết thúc `is_terminal = true` và so sánh `delivery_attempt` / `phase_rank`.<br>• Xử lý an toàn: Các bản ghi trùng lặp hoặc cũ hơn trả về `DUPLICATE` (No-op), không quăng lỗi, không làm tăng message rác trong SQS DLQ. | • Mã nguồn `ddb_writer.py` hoàn thành. |
| **Thứ 2** | **Chạy kiểm thử tự động & Demo trực quan** | • Chạy bộ test runner tự động `python run_tests.py -v`: Vượt qua toàn bộ 64/64 ca kiểm thử (**64/64 PASSED**).<br>• Chạy script demo thực tế `scripts/demo_member2_pipeline.py`: Minh chứng 5 bước vòng đời đơn hàng, xác nhận tin nhắn cũ rớt mạng đến muộn bị chặn an toàn. | • Báo cáo kiểm thử xanh 100% và log demo chi tiết. |
| **Thứ 3** | **Quản trị dữ liệu với AWS Lake Formation** | • **Khái niệm Lake Formation:** Lớp quản trị tập trung trên S3 và Glue Data Catalog, cho phép cấp quyền theo kiểu cơ sở dữ liệu (`GRANT SELECT ON table TO principal`).<br>• **Bảo mật chi tiết:** Tìm hiểu cơ chế Column-level security (ẩn cột thông tin nhạy cảm/PII) và Row-level filtering (chỉ cho phép xem dữ liệu theo chi nhánh phụ trách). | • [AWS Lake Formation Guide](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html)<br>• Thiết kế ma trận phân quyền dữ liệu. |
| **Thứ 4** | **Bàn giao Hợp đồng dữ liệu Bronze Lakehouse** | • Phối hợp với Member 3 để chuẩn hóa định dạng Parquet bàn giao cho tầng Bronze Lakehouse.<br>• Xuất dữ liệu sự kiện mẫu có đầy đủ `event_id`, `order_code`, `status`, `event_time`, `raw_uri` và phân vùng theo ngày `day(ingest_time)`. | • Schema Parquet đạt chuẩn hợp đồng giao tiếp giữa Serving và Lakehouse. |
| **Thứ 5** | **Đóng gói CDK ProcessingStack & Tổng kết** | • Kiểm tra mã nguồn AWS CDK: Khai báo `ProcessingStack` gồm Lambda Processor, IAM Execution Role, SQS FIFO event source mapping và DynamoDB Table.<br>• Họp nhóm rà soát tiến độ tuần 10. | • CDK Stack sẵn sàng deploy. |

---

### Kết quả & Năng lực đạt được sau tuần 10:

1. **Hoàn thiện module Serving đạt chuẩn chất lượng cao:** Giải quyết triệt để bài toán Out-of-Order Webhook bằng DynamoDB Conditional Writes, bảo đảm độ trễ phản hồi dưới 15ms.
2. **Nắm vững tư duy quản trị dữ liệu lớn:** Hiểu rõ cách thiết lập chính sách phân quyền tập trung bằng AWS Lake Formation phục vụ bảo vệ dữ liệu nhạy cảm của doanh nghiệp.
