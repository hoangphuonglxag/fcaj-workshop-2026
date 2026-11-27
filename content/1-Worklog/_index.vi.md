---
title: "Nhật ký công việc"
date: 2026-10-09
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

Trang này tổng hợp nhật ký công việc (Worklog) theo từng tuần trong suốt quá trình tham gia chương trình **Workforce Bootcamp - First Cloud AI Journey (FCAJ)** với định hướng chuyên sâu **Cloud Data Engineer**.

Lộ trình thực tập được thiết kế gồm 12 tuần, kết hợp chặt chẽ giữa học lý thuyết nền tảng đám mây, làm chủ hệ sinh thái dữ liệu lớn và triển khai dự án Workshop thực tế của nhóm:

### Lộ trình thực tập 12 tuần:

* **[Tuần 1: Nền tảng Cloud, AWS Fundamentals & Compute (EC2, EBS, CLI)](1.1-week1/)**
  * Làm quen văn hóa FCAJ, tìm hiểu AWS Global Infrastructure, quản lý danh tính và phân quyền (IAM), cài đặt cấu hình AWS CLI v2 và khởi tạo máy chủ ảo EC2, ổ cứng lưu trữ EBS.

* **[Tuần 2: Mạng & Bảo mật hạ tầng: Custom VPC, Subnets, NAT & VPC Endpoints](1.2-week2/)**
  * Thiết kế mạng nội bộ VPC chuẩn Multi-AZ, cấu hình Public/Private Subnet, Internet Gateway, NAT Gateway, Security Group/NACL và thiết lập VPC Endpoints cho các dịch vụ dữ liệu an toàn.

* **[Tuần 3: Cơ sở dữ liệu & Lưu trữ: Amazon DynamoDB, Amazon S3 & Amazon RDS](1.3-week3/)**
  * Nắm vững Amazon S3 làm nền tảng Data Lake, phân vùng dữ liệu (Partitioning), cấu hình vòng đời (Lifecycle Rules), triển khai Relational Database (RDS) và NoSQL Database (DynamoDB).

* **[Tuần 4: Serverless Computing & Tự động hóa Pipeline: Lambda, S3 Triggers, CloudWatch](1.4-week4/)**
  * Xây dựng kiến trúc xử lý sự kiện (Event-driven) với AWS Lambda, tự động kích hoạt ETL khi có dữ liệu mới trên S3, giám sát và cảnh báo hệ thống qua CloudWatch & EventBridge.

* **[Tuần 5: Quản lý Metadata & Truy vấn dữ liệu Serverless: AWS Glue Catalog & Athena](1.5-week5/)**
  * Thu thập lược đồ dữ liệu tự động bằng Glue Crawler, quản trị Glue Data Catalog và thực thi truy vấn phân tích SQL trực tiếp trên S3 với Amazon Athena.

* **[Tuần 6: Thu thập & Tiếp nhận dữ liệu thời gian thực: Giới thiệu Amazon Kinesis](1.6-week6/)**
  * Tìm hiểu sơ bộ về luồng dữ liệu thời gian thực (Streaming Data Ingestion) với Amazon Kinesis Data Streams và Kinesis Data Firehose.

* **[Tuần 7: Xử lý dữ liệu phân tán & Batch ETL: Apache Spark & AWS Glue ETL](1.7-week7/)**
  * Tìm hiểu xử lý dữ liệu lớn phân tán với Apache Spark, phát triển các AWS Glue ETL Jobs (PySpark) để làm sạch, nén Parquet và tối ưu hóa phân vùng Data Lake.

* **[Tuần 8: Kho dữ liệu hiện đại (Data Warehousing): Amazon Redshift & Serverless](1.8-week8/)**
  * Thiết kế kiến trúc kho dữ liệu đám mây MPP, thiết kế Star Schema, cấu hình Distribution Keys, Sort Keys và nạp dữ liệu vào Amazon Redshift.

* **[Tuần 9: Điều phối đường ống dữ liệu (Airflow) & Khởi động Dự án Workshop](1.9-week9/)**
  * Tìm hiểu công cụ điều phối luồng dữ liệu Apache Airflow (Amazon MWAA); đồng thời bắt đầu họp nhóm chốt Proposal và triển khai dự án Workshop thực tế.

* **[Tuần 10: Triển khai Workshop Nhóm & Quản trị dữ liệu (AWS Lake Formation)](1.10-week10/)**
  * Tập trung triển khai các module trong bài Workshop nhóm; đồng thời học và áp dụng quản trị dữ liệu tập trung với AWS Lake Formation (phân quyền chi tiết Table/Column/Row-level).

* **[Tuần 11: Triển khai Workshop Nhóm & Bảo mật chuyên sâu, Tối ưu chi phí](1.11-week11/)**
  * Hoàn thiện và kiểm thử tích hợp toàn bộ hệ thống Workshop; học và áp dụng mã hóa dữ liệu với AWS KMS (CMK), kiểm định chất lượng dữ liệu (Data Quality) và FinOps tối ưu chi phí.

* **[Tuần 12: Hoàn thiện Internship Report, Capstone Project & Tổng kết thực tập](1.12-week12/)**
  * Hoàn thiện toàn bộ báo cáo thực tập (Internship Report), tổng kết đồ án End-to-End Cloud Data Platform, viết tài liệu kỹ thuật Workshop và chuẩn bị bảo vệ trước Mentor.
