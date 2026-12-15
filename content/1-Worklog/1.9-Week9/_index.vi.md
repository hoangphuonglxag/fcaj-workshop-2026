---
title: "Worklog Tuần 9"
date: 2026-12-04
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9 (30/11/2026 - 04/12/2026 | Trạng thái: Đã hoàn thành):

* Nắm vững vai trò của công cụ điều phối luồng công việc (**Workflow Orchestration**) với **Apache Airflow** và **Amazon MWAA (Managed Workflows for Apache Airflow)**.
* Thực hành tự động hóa khởi tạo Data Lake bằng **AWS Lake Formation Blueprints** thông qua bài Self-Paced Lab trên AWS Skill Builder.
* Hoàn thành khóa học **Building a Data Warehouse Solution** trên AWS Skill Builder: làm chủ **Amazon Redshift Advisor**, **Redshift Streaming Ingestion (Materialized Views)**, **Amazon QuickSight (Datasets & SPICE)** và hệ thống hóa bức tranh tổng thể các tầng Ingestion - ETL - DW - Serving.
* Khởi động giai đoạn triển khai code dự án Workshop nhóm **GHN Logistics Analytics Platform** với vai trò **Member 2: Real-time Serving & State Machine Engineer**.

---

### Các đề mục kiến thức học & công việc trong tuần (Lịch học: Thứ 2 - Thứ 4 - Thứ 6):

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung tìm hiểu & Công việc thực hiện | Trạng thái & Sản phẩm |
| :---: | :--- | :--- | :--- |
| **Thứ 2**<br>(30/11) | **Workflow Orchestration, Apache Airflow & Amazon MWAA** | • **Vì sao Cron Job chưa đủ:** Quản lý phụ thuộc chéo (Dependencies), Retry tự động, Backfilling lịch sử; cấu trúc **DAG (Directed Acyclic Graph)** và các thành phần Airflow (Scheduler, Webserver, Celery Workers, MetaDatabase).<br>• **Lập trình DAGs & Amazon MWAA:** Sử dụng Operators (`PythonOperator`, `BashOperator`, `S3CreateObjectOperator`), Sensors, XComs; định nghĩa `default_args`, `schedule_interval`, luồng `task_a >> [task_b, task_c] >> task_d`; tìm hiểu dịch vụ quản lý toàn diện **Amazon MWAA** triển khai DAGs qua S3. | • **Đã hoàn thành (30/11)**<br>• [Apache Airflow Core Concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/index.html)<br>• [Amazon MWAA User Guide](https://docs.aws.amazon.com/mwaa/latest/userguide/what-is-mwaa.html) |
| **Thứ 4**<br>(02/12) | **Lab: Automate Data Lake Creation using AWS Lake Formation Blueprints** | • **Thực hành AWS Skill Builder Self-Paced Lab:** Triển khai tự động đường ống nạp dữ liệu từ Amazon RDS vào Amazon S3 Data Lake bằng **AWS Lake Formation Blueprints** thay vì cấu hình thủ công từng Crawler và Glue Job rời rạc.<br>• **Quy trình thực hành:** Cấu hình **AWS Glue JDBC Connection** tới RDS -> Chọn mẫu Blueprint (*Database Snapshot / Incremental Database*) -> Tự động sinh **AWS Glue Workflow (Triggers, Crawlers, ETL Jobs)** -> Giám sát DAG -> Dùng **Amazon Athena** truy vấn SQL xác minh bảng dữ liệu mới tạo trên S3.<br>• **Cập nhật báo cáo (02/12):** Chuẩn hóa toàn bộ 12 tuần Worklog theo lịch Thứ 2 - 4 - 6 và bật `buildFuture = true` trên Hugo. | • **Đã hoàn thành (02/12)**<br>• [Lab: AWS Lake Formation Blueprints](https://lab.builder-labs.skillbuilder.aws/sa/lab/arn%3Aaws%3Alearningcontent%3Aus-east-1%3A470679935125%3Ablueprintversion%2FSPL-BE-200-ANDED2-1%3A1.0.6-0244da91/en-US)<br>• [Chứng nhận hoàn thành (Google Drive)](https://drive.google.com/drive/folders/1gv_LUholWrmcCkfjnFeojdfrbCGuyN_b) |
| **Thứ 6**<br>(04/12) | **Khóa học: Building a Data Warehouse Solution, Hệ sinh thái OLAP/Streaming & Chốt Contract Workshop** | • **Hoàn thành khóa học AWS Skill Builder:** Tìm hiểu tối ưu vận hành với **Amazon Redshift Advisor**, nạp luồng trực tiếp qua **Redshift Streaming Ingestion (Materialized Views)**, xây dựng **Amazon QuickSight Datasets** và quản trị bộ nhớ **SPICE**.<br>• **Hệ thống hóa kiến trúc Modern Data Platform:**<br>&emsp; + **MPP Execution Flow:** Nhận truy vấn -> Coordinator phân tích -> Phân phối xuống node -> Xử lý song song -> Tổng hợp -> Trả kết quả.<br>&emsp; + **So sánh OLAP Engines:** Đánh giá Redshift, Snowflake, BigQuery, Databricks, ClickHouse, Apache Doris, StarRocks, Trino, DuckDB, Iceberg+Spark, Fabric theo SQL OLAP, Real-time, BI Concurrency và độ khó vận hành.<br>&emsp; + **Streaming, ETL & Serving Layer:** Phân biệt **Kinesis Data Streams**, **Data Firehose**, **Amazon MSK (Managed Kafka)**; tầng ETL (**Amazon EMR với Spark/Hive/Iceberg, AWS Glue**); tầng Serving/Consumption (**QuickSight + SPICE, Athena, Redshift, DynamoDB**).<br>• **Họp nhóm HelloWorld:** Rà soát kiến trúc v5.0 **GHN Logistics Analytics Platform** và chốt hợp đồng dữ liệu (Contracts) cho module Member 2 bước sang Tuần 10. | • **Đã hoàn thành (04/12)**<br>• [Redshift Advisor Recommendations](https://docs.aws.amazon.com/redshift/latest/dg/advisor-recommendations.html)<br>• [Redshift Streaming Ingestion](https://docs.aws.amazon.com/redshift/latest/dg/materialized-view-streaming-ingestion.html)<br>• [QuickSight Datasets & SPICE](https://docs.aws.amazon.com/quicksight/latest/user/managing-spice-capacity.html)<br>• [Chứng nhận hoàn thành (Google Drive)](https://drive.google.com/drive/folders/1gv_LUholWrmcCkfjnFeojdfrbCGuyN_b) |

---

### Tiêu chí & Năng lực đạt được sau tuần 9:

1. **Tự động hóa khởi tạo Data Lake:** Thực hành thành thạo cơ chế Lake Formation Blueprints tự động sinh AWS Glue Workflows nạp dữ liệu từ RDS lên S3 và kiểm chứng bằng Athena.
2. **Làm chủ giải pháp Data Warehouse & BI Serving:** Hiểu sâu cơ chế MPP, Redshift Advisor, Streaming Ingestion vào Materialized Views, quản trị QuickSight SPICE và so sánh đánh đổi giữa các nền tảng OLAP/Streaming hiện đại.
3. **Sẵn sàng triển khai Workshop Nhóm:** Khóa toàn bộ hợp đồng dữ liệu đầu vào/đầu ra cho module Member 2 (Real-time Serving & State Machine).

---

### Minh chứng & Chứng nhận hoàn thành:

* **Thư mục Chứng nhận AWS Skill Builder (Google Drive):** [Xem các chứng nhận hoàn thành](https://drive.google.com/drive/folders/1gv_LUholWrmcCkfjnFeojdfrbCGuyN_b)
