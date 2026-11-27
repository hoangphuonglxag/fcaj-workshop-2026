---
title: "Worklog Tuần 3"
date: 2026-10-23
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Nắm vững kiến trúc và tính năng của **Amazon S3 (Simple Storage Service)** — "trái tim" của mọi Data Lake hiện đại trên đám mây.
* Hiểu chiến lược phân vùng dữ liệu (**Data Partitioning**) và tối ưu chi phí lưu trữ với **S3 Storage Classes** và **Lifecycle Rules**.
* So sánh 3 mô hình lưu trữ chủ đạo: **Block Storage (EBS)**, **File Storage (EFS)**, và **Object Storage (S3)**.
* Tìm hiểu cơ sở dữ liệu quan hệ **Amazon RDS (PostgreSQL/MySQL)** — nguồn phát sinh dữ liệu tác nghiệp (OLTP Source) cần trích xuất cho các đường ống dữ liệu.
* Nắm vững kiến trúc NoSQL Serverless của **Amazon DynamoDB** (Partition Key, Sort Key) và ứng dụng trong việc quản lý trạng thái đường ống dữ liệu (State & Checkpointing).
* Tìm hiểu giải pháp giả lập S3 cục bộ với **MinIO** trên Docker cá nhân để thực hành mà không cần thẻ tín dụng.

---

### Các đề mục kiến thức cần học & nghiên cứu trong tuần:

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung cần tìm hiểu & Từ khóa cốt lõi | Tài liệu & Công cụ học tập đề xuất |
| :---: | :--- | :--- | :--- |
| **Thứ 6** | **Amazon S3 & Kiến trúc Data Lake** | • **Khái niệm Object Storage:** Phân biệt với File System truyền thống (Key, Value, Metadata, Version ID).<br>• **Quy ước đặt tên Bucket:** Toàn cầu duy nhất (Globally unique namespace), định dạng S3 URI (`s3://bucket-name/prefix/`).<br>• **Data Partitioning:** Vì sao Data Engineer chia thư mục theo dạng `year=YYYY/month=MM/day=DD/` hoặc `country=VN/` (giúp các công cụ như Athena, Spark quét ít dữ liệu hơn, tăng tốc độ và giảm 90% chi phí). | • [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)<br>• [Data Partitioning Best Practices on AWS](https://docs.aws.amazon.com/athena/latest/ug/partitions.html) |
| **Thứ 7** | **S3 Tối ưu chi phí & Bảo mật** | • **Các tầng lưu trữ (Storage Classes):** S3 Standard, S3 Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier Instant Retrieval, Glacier Flexible, Glacier Deep Archive.<br>• **S3 Lifecycle Rules:** Thiết lập quy tắc tự động chuyển file thô (Raw) sang Glacier sau 90 ngày và xóa sau 365 ngày.<br>• **S3 Security:** Bật tính năng *Block Public Access*, cấu hình *Bucket Policy (JSON)*, mã hóa dữ liệu khi nghỉ (*SSE-S3, SSE-KMS*), và bật *Versioning*. | • [S3 Storage Classes Comparison](https://aws.amazon.com/s3/storage-classes/)<br>• [S3 Lifecycle Management](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| **Thứ 2** | **So sánh Lưu trữ & Giả lập Local** | • **Ma trận so sánh:** Amazon EBS (gắn 1 EC2, tốc độ cao) vs Amazon EFS (chia sẻ nhiều EC2 qua giao thức NFS) vs Amazon S3 (truy cập qua API HTTP, không giới hạn dung lượng).<br>• **Thực hành Local không cần thẻ:** Cài đặt **MinIO** bằng Docker trên máy cá nhân để giả lập S3 API; viết script Python (`boto3`) để upload, download và tạo partition trên MinIO y hệt trên AWS S3 thật. | • [Chạy MinIO bằng Docker](https://min.io/docs/minio/container/index.html)<br>• [Thư viện Python AWS SDK: Boto3 S3](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html) |
| **Thứ 3** | **Amazon RDS (Relational Database)** | • **Khái niệm Managed Database:** AWS quản lý việc patching OS, tự động backup, bảo trì phần cứng.<br>• **Kiến trúc RDS:** Multi-AZ Deployment (Dự phòng đồng bộ phục vụ High Availability / Disaster Recovery) vs Read Replicas (Nhân bản bất đồng bộ phục vụ tăng tốc đọc).<br>• **Góc nhìn Data Engineer:** Làm sao trích xuất dữ liệu từ RDS (Full load vs Incremental load qua CDC - Change Data Capture). | • [Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)<br>• Video: Amazon RDS Multi-AZ vs Read Replica Explained |
| **Thứ 4** | **Amazon DynamoDB (NoSQL Database)** | • **Bản chất DynamoDB:** Cơ sở dữ liệu NoSQL dạng Key-Value / Document, hoàn toàn Serverless, tự động scale, độ trễ dưới 10 mili-giây.<br>• **Thiết kế Data Model:** Khái niệm Partition Key (Hash key), Sort Key (Range key) để tạo Primary Key.<br>• **Chỉ mục phụ:** Global Secondary Index (GSI) và Local Secondary Index (LSI).<br>• **Ứng dụng cho DE:** Lưu trữ trạng thái pipeline (ví dụ: ngày giờ lần cuối ETL chạy thành công), bảng tra cứu metadata nhanh. | • [Amazon DynamoDB Core Concepts](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html)<br>• [DynamoDB Local (chạy thử nghiệm offline)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html) |
| **Thứ 5** | **Thiết kế mô hình Data Lake & Tổng kết** | • Thiết kế sơ đồ kiến trúc lưu trữ 3 tầng chuẩn Data Lakehouse trên S3: **Bronze (Raw Zone)** -> **Silver (Cleansed/Curated Zone)** -> **Gold (Aggregated/Business Zone)**.<br>• Ôn tập các câu hỏi trắc nghiệm liên quan đến S3 Lifecycle, RDS Multi-AZ và DynamoDB Primary Key. | • [Medallion Architecture Overview (Databricks / AWS)](https://aws.amazon.com/blogs/big-data/) |

---

### Tiêu chí & Năng lực cần đạt sau tuần 3:

1. **Làm chủ lưu trữ Data Lake:** Hiểu vì sao S3 là tiêu chuẩn vàng cho Data Lake, biết cách đặt tên tiền tố và phân vùng tối ưu tốc độ đọc của Spark / Athena.
2. **Kỹ năng tối ưu chi phí:** Biết cách lựa chọn đúng S3 Storage Class và thiết lập Lifecycle Policy để cắt giảm tới 70-80% chi phí lưu trữ cho doanh nghiệp.
3. **Phân biệt đúng Database:** Biết khi nào nên chọn RDS (quan hệ, ACID, dữ liệu giao dịch chuẩn hóa) và khi nào nên dùng DynamoDB (NoSQL, tốc độ cao, truy vấn theo key, phi cấu trúc).
