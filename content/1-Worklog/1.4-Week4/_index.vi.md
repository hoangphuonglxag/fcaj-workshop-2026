---
title: "Worklog Tuần 4"
date: 2026-10-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Nắm vững nguyên lý **Điện toán không máy chủ (Serverless Computing)** với dịch vụ **AWS Lambda** — công cụ cốt lõi để viết các tác vụ xử lý dữ liệu vi mô (Micro-batch ETL).
* Hiểu sâu kiến trúc hướng sự kiện (**Event-driven Architecture**): Cơ chế tự động kích hoạt pipeline bằng **S3 Event Notifications**.
* Tìm hiểu cách đóng gói thư viện phụ thuộc (Python dependencies như Pandas, Requests, PyArrow) thông qua **AWS Lambda Layers**.
* Sử dụng **Amazon CloudWatch (Logs, Metrics, Alarms)** để theo dõi nhật ký hoạt động, giám sát hiệu năng và thiết lập cảnh báo khi đường ống dữ liệu gặp sự cố.
* Lập lịch chạy tự động cho các tác vụ định kỳ (Cron jobs) bằng **Amazon EventBridge**.
* Viết và kiểm thử mã nguồn Lambda Function cục bộ trên máy tính bằng Python và mẫu dữ liệu sự kiện (Mock Event JSON).

---

### Các đề mục kiến thức cần học & nghiên cứu trong tuần:

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung cần tìm hiểu & Từ khóa cốt lõi | Tài liệu & Công cụ học tập đề xuất |
| :---: | :--- | :--- | :--- |
| **Thứ 6** | **Tổng quan AWS Lambda & Serverless** | • **Khái niệm Serverless:** Không cần quản lý OS, tự động co giãn theo tải (Concurrency), chỉ trả tiền khi code thực thi (tính theo mili-giây).<br>• **Các thông số kỹ thuật cốt lõi:** Giới hạn thời gian chạy tối đa (Timeout: 15 phút), phân bổ bộ nhớ (RAM: 128 MB đến 10 GB), dung lượng ổ đĩa tạm thời (`/tmp`: tối đa 10 GB).<br>• **Cấu trúc hàm Lambda:** `def lambda_handler(event, context):` — phân tích cấu trúc đối tượng `event` và `context`. | • [AWS Lambda Fundamentals](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)<br>• [Lambda Execution Environment Lifecycle](https://docs.aws.amazon.com/lambda/latest/dg/runtimes-context.html) |
| **Thứ 7** | **Event-driven Pipeline & S3 Triggers** | • **Mô hình Event-driven:** Phân biệt luồng kéo định kỳ (Polling) vs luồng đẩy theo sự kiện (Push Event).<br>• **S3 Event Notifications:** Cấu hình sự kiện khi có file mới được tải lên (`s3:ObjectCreated:*`), lọc theo tiền tố (Prefix: `raw/`) hoặc hậu tố (Suffix: `.csv`).<br>• **IAM Role cho Lambda:** Cấp quyền cho Lambda thực thi (AWSLambdaBasicExecutionRole) và quyền đọc/ghi dữ liệu trên các S3 buckets. | • [Using AWS Lambda with Amazon S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html)<br>• [Mẫu sự kiện S3 Event JSON](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-content-structure.html) |
| **Thứ 2** | **Lambda Layers & Tối ưu hóa Code** | • **Vấn đề kích thước code:** Mặc định Lambda chỉ có sẵn thư viện chuẩn Python và `boto3`. Khi cần dùng `pandas`, `requests` hoặc `openpyxl` thì giải quyết ra sao?<br>• **Khái niệm Lambda Layers:** Cơ chế đóng gói các thư viện ngoài dùng chung cho nhiều Lambda function, giữ cho source code chính luôn nhẹ.<br>• **Thực hành viết code Python cục bộ:** Viết 1 script Python nhận file mock `event.json`, tải file CSV từ thư mục cục bộ, chuyển đổi dữ liệu và xuất ra định dạng JSON/Parquet. | • [Working with Lambda Layers](https://docs.aws.amazon.com/lambda/latest/dg/chapter-layers.html)<br>• [AWS Data Wrangler / AWS SDK for pandas](https://aws-sdk-pandas.readthedocs.io/) |
| **Thứ 3** | **Giám sát & Ghi log với CloudWatch** | • **Amazon CloudWatch Logs:** Cơ chế tự động gom log từ lệnh `print()` hoặc `logging` trong code Lambda vào **Log Groups** và **Log Streams**.<br>• **CloudWatch Metrics:** Theo dõi các chỉ số quan trọng của pipeline: *Invocations* (số lần gọi), *Duration* (thời gian chạy), *Errors* (số lần lỗi), *Throttles* (bị nghẽn).<br>• **CloudWatch Alarms:** Thiết lập ngưỡng cảnh báo (ví dụ: nếu `Errors > 0` trong 5 phút thì kích hoạt cảnh báo gửi email qua Amazon SNS). | • [Monitoring Lambda with CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatch.html)<br>• [Amazon CloudWatch Alarms Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |
| **Thứ 4** | **Lập lịch tự động với Amazon EventBridge** | • **Khái niệm EventBridge (CloudWatch Events):** Dịch vụ định tuyến sự kiện (Event Bus) trung tâm của AWS.<br>• **Scheduled Rules (Cron Jobs):** Cú pháp biểu thức Cron (`cron(0 2 * * ? *)` - chạy lúc 2h sáng mỗi ngày) hoặc Rate (`rate(1 hour)`).<br>• **Ứng dụng cho Data Engineer:** Tự động kích hoạt các job cào dữ liệu định kỳ hoặc kích hoạt batch audit kiểm tra tính toàn vẹn dữ liệu. | • [Amazon EventBridge Scheduled Rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html)<br>• [Cron Expression Reference for AWS](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-cron-expressions.html) |
| **Thứ 5** | **Tổng kết 4 tuần nền tảng & Đánh giá** | • Xâu chuỗi toàn bộ kiến thức 4 tuần đầu: IAM -> VPC -> S3/Database -> Lambda/CloudWatch.<br>• Vẽ sơ đồ luồng dữ liệu tự động hoàn chỉnh: Client upload file -> S3 Raw -> S3 Trigger -> Lambda xử lý -> S3 Processed & CloudWatch ghi log.<br>• Đánh giá năng lực sẵn sàng bước vào các tuần chuyên sâu về Big Data & Data Engineering (Glue, Athena, EMR, Redshift). | • [Building Serverless Data Pipelines on AWS Whitepaper](https://aws.amazon.com/serverless/) |

---

### Tiêu chí & Năng lực cần đạt sau tuần 4:

1. **Hiểu bản chất Serverless:** Nắm vững giới hạn và điểm mạnh của AWS Lambda; hiểu khi nào nên dùng Lambda (file nhẹ, xử lý dưới 15 phút) và khi nào cần chuyển sang AWS Glue / EMR (dữ liệu lớn hàng GB/TB).
2. **Tư duy kiến trúc hướng sự kiện:** Thiết kế được luồng xử lý dữ liệu tự động hóa hoàn toàn không cần can thiệp thủ công (Automated Data Ingestion).
3. **Kỹ năng giám sát vận hành:** Biết cách tra cứu nguyên nhân lỗi trong CloudWatch Logs khi pipeline dữ liệu thất bại và thiết lập cảnh báo tự động.
