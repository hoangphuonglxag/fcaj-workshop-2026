---
title: "Worklog Tuần 4"
date: 2026-10-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4 (26/10/2026 - 30/10/2026 | Trạng thái: Đã hoàn thành):

* Nắm vững nguyên lý **Điện toán không máy chủ (Serverless Computing)** với dịch vụ **AWS Lambda** — công cụ cốt lõi để viết các tác vụ xử lý dữ liệu vi mô (Micro-batch ETL).
* Hiểu sâu kiến trúc hướng sự kiện (**Event-driven Architecture**): Cơ chế tự động kích hoạt pipeline bằng **S3 Event Notifications**.
* Tìm hiểu cách đóng gói thư viện phụ thuộc (Python dependencies như Pandas, Requests, PyArrow) thông qua **AWS Lambda Layers**.
* Sử dụng **Amazon CloudWatch (Logs, Metrics, Alarms)** để theo dõi nhật ký hoạt động, giám sát hiệu năng và thiết lập cảnh báo khi đường ống dữ liệu gặp sự cố.
* Lập lịch chạy tự động cho các tác vụ định kỳ (Cron jobs) bằng **Amazon EventBridge**.

---

### Các đề mục kiến thức học & nghiên cứu trong tuần (Lịch học: Thứ 2 - Thứ 4 - Thứ 6):

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung tìm hiểu & Từ khóa cốt lõi | Tài liệu & Công cụ học tập đề xuất |
| :---: | :--- | :--- | :--- |
| **Thứ 2**<br>(26/10) | **AWS Lambda, Serverless & S3 Event Triggers** | • **Nguyên lý Serverless:** Không quản trị OS, tự động co giãn (Concurrency), tính phí theo mili-giây; các giới hạn kỹ thuật (Timeout tối đa 15 phút, RAM 128 MB - 10 GB, `/tmp` tối đa 10 GB); cấu trúc hàm `def lambda_handler(event, context):`.<br>• **Event-driven & S3 Triggers:** Phân biệt Polling vs Push Event; cấu hình S3 Event Notifications (`s3:ObjectCreated:*`) lọc theo Prefix/Suffix; cấp quyền IAM Role cho Lambda đọc/ghi S3 và ghi log. | • [AWS Lambda Fundamentals](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)<br>• [Using AWS Lambda with Amazon S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html)<br>• [Mẫu sự kiện S3 Event JSON](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-content-structure.html) |
| **Thứ 4**<br>(28/10) | **Lambda Layers, Code Local & Giám sát CloudWatch** | • **Lambda Layers & Thực hành Python Local:** Đóng gói thư viện ngoài (`pandas`, `requests`, `pyarrow`) dùng chung giữa nhiều hàm; viết script Python đọc file mock `event.json` cục bộ, chuyển đổi CSV sang JSON/Parquet.<br>• **Amazon CloudWatch:** Thu gom nhật ký qua Log Groups & Log Streams; theo dõi Metrics trọng yếu (*Invocations, Duration, Errors, Throttles*); cấu hình CloudWatch Alarms gửi cảnh báo qua Amazon SNS khi `Errors > 0`. | • [Working with Lambda Layers](https://docs.aws.amazon.com/lambda/latest/dg/chapter-layers.html)<br>• [Monitoring Lambda with CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatch.html)<br>• [CloudWatch Alarms Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |
| **Thứ 6**<br>(30/10) | **Lập lịch Amazon EventBridge & Tổng kết 4 tuần nền tảng** | • **Amazon EventBridge (Scheduled Rules):** Event Bus trung tâm của AWS; cú pháp Cron (`cron(0 2 * * ? *)`) và Rate (`rate(1 hour)`) kích hoạt các tác vụ nạp dữ liệu và đối soát định kỳ.<br>• **Tổng kết giai đoạn nền tảng:** Xâu chuỗi hoàn chỉnh kiến trúc 4 tuần đầu (`IAM -> VPC -> S3/Database -> Lambda/CloudWatch/EventBridge`) và vẽ sơ đồ luồng dữ liệu tự động hóa hoàn chỉnh. | • [Amazon EventBridge Scheduled Rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html)<br>• [Building Serverless Data Pipelines on AWS](https://aws.amazon.com/serverless/) |

---

### Tiêu chí & Năng lực cần đạt sau tuần 4:

1. **Hiểu bản chất Serverless:** Nắm vững giới hạn và điểm mạnh của AWS Lambda; biết khi nào dùng Lambda (xử lý nhẹ dưới 15 phút) và khi nào chuyển sang AWS Glue / EMR.
2. **Tư duy kiến trúc hướng sự kiện:** Thiết kế được luồng xử lý dữ liệu tự động hóa hoàn toàn không cần can thiệp thủ công (Automated Data Ingestion).
3. **Kỹ năng giám sát vận hành:** Biết tra cứu nguyên nhân lỗi trong CloudWatch Logs và thiết lập cảnh báo tự động khi pipeline gặp sự cố.
