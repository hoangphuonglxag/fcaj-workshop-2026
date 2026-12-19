---
title: "Nhật ký công việc"
date: 2026-12-20
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

Trang này tổng hợp nhật ký công việc (Worklog) theo từng tuần trong suốt quá trình tham gia chương trình **Workforce Bootcamp - First Cloud AI Journey (FCAJ)** với định hướng chuyên sâu **Cloud Data Engineer** (lịch học và thực hành AWS cố định vào **Thứ 2 - Thứ 4 - Thứ 6** hằng tuần).

> **Trạng thái cập nhật hiện tại (20/12/2026):** Đã hoàn thành **Tuần 1 đến Tuần 11** (đã deploy 5 stacks AWS CDK lên AWS Cloud ngày 17/12, quay hoàn chỉnh video demo, chụp đầy đủ ảnh minh chứng AWS Console, vẽ sơ đồ kiến trúc và hoàn thành các khóa học trực tuyến thuộc **AWS Skill Builder — Data Engineer Learning Plan**); **Tuần 12** là tuần tổng kết và bảo vệ báo cáo thực tập.

### Chứng nhận Khóa học Trực tuyến — AWS Skill Builder (DE Learning Plan):
* Trong quá trình thực tập (đặc biệt giai đoạn **01/12 – 18/12/2026** song song với triển khai dự án Workshop nhóm), mình đã chủ động hoàn thành các khóa học và bài lab thuộc lộ trình **AWS Skill Builder (Data Engineer Learning Plan)**.
* **Thư mục tổng hợp chứng nhận (Google Drive):** [Skill Builder (DE Learning Plan) — Certificates](https://drive.google.com/drive/folders/1gv_LUholWrmcCkfjnFeojdfrbCGuyN_b)

### Lộ trình thực tập 12 tuần:

* **[Tuần 1 (05/10 - 09/10/2026) - Đã hoàn thành: Nền tảng Cloud, AWS Fundamentals & Compute (EC2, EBS, CLI)](1.1-week1/)**
  * Làm quen văn hóa FCAJ, tìm hiểu AWS Global Infrastructure, quản lý danh tính và phân quyền (IAM), cài đặt AWS CLI v2, LocalStack và máy chủ ảo EC2, ổ cứng lưu trữ EBS.

* **[Tuần 2 (12/10 - 16/10/2026) - Đã hoàn thành: Mạng & Bảo mật hạ tầng (Custom VPC, Subnets, NAT & VPC Endpoints)](1.2-week2/)**
  * Thiết kế mạng nội bộ VPC chuẩn Multi-AZ, cấu hình Public/Private Subnet, Internet Gateway, NAT Gateway, Security Group/NACL và thiết lập VPC Endpoints cho các dịch vụ dữ liệu an toàn.

* **[Tuần 3 (19/10 - 23/10/2026) - Đã hoàn thành: Cơ sở dữ liệu & Lưu trữ (Amazon S3, RDS & DynamoDB)](1.3-week3/)**
  * Nắm vững Amazon S3 làm nền tảng Data Lake, phân vùng dữ liệu, vòng đời lưu trữ, triển khai RDS và DynamoDB; đăng tải Blog 1 về AWS Glue (20/10/2026).

* **[Tuần 4 (26/10 - 30/10/2026) - Đã hoàn thành: Serverless Computing & Tự động hóa Pipeline (Lambda, S3 Triggers, CloudWatch)](1.4-week4/)**
  * Xây dựng kiến trúc hướng sự kiện với AWS Lambda, S3 Triggers, CloudWatch và EventBridge; đăng tải Blog 2 so sánh AWS Glue vs AWS Lambda (28/10/2026).

* **[Tuần 5 (02/11 - 06/11/2026) - Đã hoàn thành: Quản lý Metadata & Truy vấn Serverless (AWS Glue Catalog & Athena)](1.5-week5/)**
  * Thu thập lược đồ tự động bằng Glue Crawler, quản trị Glue Data Catalog và truy vấn SQL trực tiếp trên S3 với Amazon Athena; đăng tải Blog 3 về AWS Glue Bookmarks (03/11/2026).

* **[Tuần 6 (09/11 - 13/11/2026) - Đã hoàn thành: Thu thập dữ liệu thời gian thực (Amazon Kinesis)](1.6-week6/)**
  * Tìm hiểu kiến trúc luồng dữ liệu thời gian thực với Amazon Kinesis Data Streams, Amazon Data Firehose và so sánh với SQS FIFO.

* **[Tuần 7 (16/11 - 20/11/2026) - Đã hoàn thành: Xử lý phân tán & Batch ETL (Apache Spark & AWS Glue ETL)](1.7-week7/)**
  * Học xử lý phân tán Apache Spark, AWS Glue ETL (PySpark), Apache Iceberg và tham dự sự kiện **AWS AI Community Day 2026** (21/11/2026).

* **[Tuần 8 (23/11 - 27/11/2026) - Đã hoàn thành: Kho dữ liệu hiện đại (Amazon Redshift) & Chuẩn hóa Tài liệu Báo cáo](1.8-week8/)**
  * Thiết kế Star Schema, tối ưu Distribution/Sort Keys trên Amazon Redshift; đồng thời hoàn thiện tài liệu Proposal, sơ đồ kiến trúc GHN, Blogs, Events và triển khai website báo cáo lên GitHub Pages (27/11/2026).

* **[Tuần 9 (30/11 - 04/12/2026) - Đã hoàn thành: Điều phối Airflow, Lab Lake Formation Blueprints & Khóa học Data Warehouse](1.9-week9/)**
  * Học Apache Airflow (Amazon MWAA), hoàn thành lab **Automate Data Lake Creation using AWS Lake Formation Blueprints** (02/12), hoàn thành khóa học **Building a Data Warehouse Solution** (Redshift Advisor, Streaming Ingestion, QuickSight SPICE, so sánh hệ sinh thái OLAP/Streaming ngày 04/12) và chốt Contract Workshop nhóm.

* **[Tuần 10 (07/12 - 11/12/2026) - Đã hoàn thành: Triển khai Workshop Nhóm & Quản trị dữ liệu (AWS Lake Formation)](1.10-week10/)**
  * Hoàn thiện phát triển module Member 2 trong bài Workshop nhóm; áp dụng phân quyền tập trung với AWS Lake Formation và Masking View.

* **[Tuần 11 (14/12 - 18/12/2026) - Đã hoàn thành: Deploy AWS Cloud (17/12), Quay Video Demo & Hoàn thiện Nộp Workshop](1.11-week11/)**
  * Kiểm thử tích hợp End-to-End, Chaos Test, áp dụng KMS/DQDL/FinOps; deploy thành công 5 stacks AWS CDK lên AWS Cloud (17/12), quay xong video demo, chụp đủ ảnh minh chứng AWS Console và hoàn thiện toàn bộ tài liệu nộp Workshop.

* **[Tuần 12 (21/12 - 25/12/2026) - Kế hoạch dự kiến: Hoàn thiện Internship Report, Capstone Project & Bảo vệ thực tập](1.12-week12/)**
  * Hoàn thiện toàn bộ Báo cáo thực tập, tổng kết đồ án End-to-End Cloud Data Platform, diễn tập demo và bảo vệ trước Mentor FCAJ.
