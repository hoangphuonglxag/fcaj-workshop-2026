---
title: "Worklog Tuần 3"
date: 2026-10-23
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3 (19/10/2026 - 23/10/2026 | Trạng thái: Đã hoàn thành):

* Nắm vững kiến trúc và tính năng của **Amazon S3 (Simple Storage Service)** — nền tảng trung tâm của mọi Data Lake hiện đại trên đám mây.
* Hiểu chiến lược phân vùng dữ liệu (**Data Partitioning**) và tối ưu chi phí lưu trữ với **S3 Storage Classes** và **Lifecycle Rules**.
* So sánh 3 mô hình lưu trữ chủ đạo: **Block Storage (EBS)**, **File Storage (EFS)**, và **Object Storage (S3)**.
* Tìm hiểu cơ sở dữ liệu quan hệ **Amazon RDS (PostgreSQL/MySQL)** — nguồn phát sinh dữ liệu tác nghiệp (OLTP Source) cho các đường ống dữ liệu.
* Nắm vững kiến trúc NoSQL Serverless của **Amazon DynamoDB** (Partition Key, Sort Key, GSI/LSI) và ứng dụng quản lý trạng thái pipeline.
* Thực hành giả lập S3 cục bộ với **MinIO** trên Docker cá nhân.

---

### Các đề mục kiến thức học & nghiên cứu trong tuần (Lịch học: Thứ 2 - Thứ 4 - Thứ 6):

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung tìm hiểu & Từ khóa cốt lõi | Tài liệu & Công cụ học tập đề xuất |
| :---: | :--- | :--- | :--- |
| **Thứ 2**<br>(19/10) | **Amazon S3, Data Lake Partitioning & Bảo mật** | • **Object Storage & Partitioning:** Phân biệt Object Storage (Key, Value, Metadata, Version ID) với File System truyền thống; quy ước đặt tên Bucket toàn cầu duy nhất; chiến lược phân vùng `year=YYYY/month=MM/day=DD/` giúp Athena/Spark cắt giảm tới 90% dữ liệu quét.<br>• **Storage Classes & Lifecycle Rules:** S3 Standard, Intelligent-Tiering, Standard-IA, Glacier Instant/Flexible/Deep Archive; cấu hình tự động chuyển Raw data sang Glacier sau 90 ngày.<br>• **S3 Security:** Block Public Access, Bucket Policy (JSON), mã hóa `SSE-S3` / `SSE-KMS` và Versioning. | • [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)<br>• [S3 Storage Classes Comparison](https://aws.amazon.com/s3/storage-classes/)<br>• [S3 Lifecycle Management](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| **Thứ 4**<br>(21/10) | **So sánh Lưu trữ, Giả lập MinIO & Amazon RDS** | • **Ma trận lưu trữ:** So sánh Amazon EBS (Block, 1 EC2) vs Amazon EFS (NFS chia sẻ nhiều EC2) vs Amazon S3 (HTTP API, không giới hạn dung lượng).<br>• **Thực hành Local với MinIO:** Khởi chạy **MinIO** trên Docker và viết script Python (`boto3`) upload/download tạo phân vùng S3 cục bộ.<br>• **Amazon RDS (Relational Database):** Khái niệm Managed Database; phân biệt Multi-AZ Deployment (HA/DR đồng bộ) vs Read Replicas (tăng tốc đọc bất đồng bộ); trích xuất dữ liệu từ RDS (Full Load vs CDC - Change Data Capture). | • [Chạy MinIO bằng Docker](https://min.io/docs/minio/container/index.html)<br>• [Boto3 S3 Reference](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html)<br>• [Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |
| **Thứ 6**<br>(23/10) | **Amazon DynamoDB & Mô hình Data Lakehouse 3 tầng** | • **Bản chất DynamoDB:** NoSQL Key-Value / Document Serverless, độ trễ dưới 10 ms.<br>• **Data Modeling:** Thiết kế Primary Key gồm Partition Key (Hash) và Sort Key (Range); chỉ mục phụ GSI và LSI; ứng dụng lưu trạng thái đường ống dữ liệu và tra cứu metadata nhanh.<br>• **Medallion Architecture:** Thiết kế sơ đồ lưu trữ 3 tầng trên S3: **Bronze (Raw)** -> **Silver (Curated)** -> **Gold (Aggregated)** và ôn tập kiến thức S3, RDS, DynamoDB. | • [Amazon DynamoDB Core Concepts](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html)<br>• [DynamoDB Local Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html)<br>• [AWS Big Data Architecture Blog](https://aws.amazon.com/blogs/big-data/) |

---

### Tiêu chí & Năng lực cần đạt sau tuần 3:

1. **Làm chủ lưu trữ Data Lake:** Hiểu vì sao S3 là tiêu chuẩn vàng cho Data Lake, biết cách đặt tên tiền tố và phân vùng tối ưu tốc độ đọc của Spark / Athena.
2. **Kỹ năng tối ưu chi phí:** Biết cách lựa chọn đúng S3 Storage Class và thiết lập Lifecycle Policy để cắt giảm 70-80% chi phí lưu trữ.
3. **Phân biệt đúng Database:** Biết khi nào nên chọn RDS (quan hệ, ACID, giao dịch chuẩn hóa) và khi nào nên dùng DynamoDB (NoSQL, độ trễ thấp, truy vấn theo key).
