---
title: "Worklog Tuần 6"
date: 2026-11-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6 (09/11/2026 - 13/11/2026 | Trạng thái: Đã hoàn thành):

* Tìm hiểu kiến trúc thu thập và tiếp nhận dữ liệu thời gian thực (**Real-time Streaming Data Ingestion**) với hệ sinh thái **Amazon Kinesis**.
* Phân biệt rõ vai trò, kiến trúc và bài toán áp dụng của **Amazon Kinesis Data Streams (KDS)** và **Amazon Data Firehose (KDF)**.
* Nắm vững các khái niệm cốt lõi trong xử lý luồng: **Shards, Partition Key, Sequence Number, Buffering Hints** và lưu giữ dữ liệu (Data Retention).
* So sánh các lựa chọn hàng đợi và luồng sự kiện trên AWS (**Amazon SQS FIFO vs Amazon Kinesis**) để lựa chọn giải pháp phù hợp với từng quy mô tải.

---

### Các đề mục kiến thức học & nghiên cứu trong tuần (Lịch học: Thứ 2 - Thứ 4 - Thứ 6):

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung tìm hiểu & Từ khóa cốt lõi | Tài liệu & Công cụ học tập đề xuất |
| :---: | :--- | :--- | :--- |
| **Thứ 2**<br>(09/11) | **Tổng quan Streaming Data & Amazon Kinesis Data Streams (KDS)** | • **Bản chất Streaming Data:** Phân biệt xử lý theo lô (Batch) với xử lý luồng thời gian thực (IoT sensors, Clickstream, Logs, đơn hàng giao vận).<br>• **Kiến trúc KDS:** Cơ chế **Shards** (1 Shard = 1 MB/s hoặc 1.000 bản ghi/giây chiều ghi; 2 MB/s chiều đọc); vai trò của **Partition Key** trong phân tán dữ liệu đều giữa các Shard; so sánh chế độ **On-Demand** và **Provisioned**; thời gian lưu trữ mặc định 24 giờ (mở rộng tối đa 365 ngày). | • [Amazon Kinesis Data Streams Guide](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)<br>• [KDS Capacity Modes](https://docs.aws.amazon.com/streams/latest/dev/how-do-i-size-a-stream.html) |
| **Thứ 4**<br>(11/11) | **Amazon Data Firehose (KDF) & Chuyển đổi dữ liệu Near Real-time** | • **Bản chất Firehose:** Dịch vụ nạp luồng dữ liệu hoàn toàn Serverless (Near real-time, độ trễ tối thiểu 60 giây), không cần quản trị Shard.<br>• **Tính năng nổi bật:** Cấu hình **Buffer Size** và **Buffer Interval**; gọi AWS Lambda chuyển đổi dữ liệu trên đường truyền (In-flight Transformation); tự động chuyển đổi JSON sang **Apache Parquet/ORC** nhờ kết nối Glue Data Catalog trước khi ghi thẳng vào Amazon S3 hoặc Redshift. | • [Amazon Data Firehose Developer Guide](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html)<br>• [Converting Input Data Format in Firehose](https://docs.aws.amazon.com/firehose/latest/dev/record-format-conversion.html) |
| **Thứ 6**<br>(13/11) | **So sánh kiến trúc Ingestion (SQS FIFO vs Kinesis) & Tổng kết Tuần 6** | • **Ma trận quyết định kiến trúc:** So sánh **Amazon SQS FIFO** (hàng đợi tách rời đảm bảo thứ tự nghiêm ngặt theo `MessageGroupId`, phù hợp xử lý trạng thái đơn hàng) với **Kinesis Data Streams** (nhiều Consumer cùng đọc song song một luồng sự kiện) và **Data Firehose** (đổ dữ liệu thẳng vào Data Lake S3).<br>• **Ôn tập & Đánh giá:** Hệ thống hóa sơ đồ kiến trúc Streaming trên AWS và chuẩn bị kiến thức cho tuần xử lý phân tán Spark / Glue ETL. | • [Choosing Between AWS Messaging Services](https://aws.amazon.com/blogs/compute/choosing-between-messaging-services-for-serverless-applications/)<br>• Ghi chú tổng hợp so sánh KDS, KDF và SQS FIFO |

---

### Kết quả & Năng lực cần đạt sau tuần 6:

1. **Hiểu bản chất Streaming Ingestion:** Nắm vững cơ chế hoạt động của Shards, Partition Key và Buffering trong hệ sinh thái Amazon Kinesis.
2. **Phân biệt chính xác KDS và KDF:** Biết khi nào cần độ trễ mili-giây tùy biến với KDS và khi nào nên dùng Firehose để nạp trực tiếp vào S3 Data Lake nhằm tối ưu vận hành.
3. **Tư duy chọn dịch vụ Ingestion:** Hiểu rõ ưu nhược điểm giữa SQS FIFO và Kinesis khi thiết kế các đường ống thu nạp dữ liệu sự kiện.
