---
title: "Worklog Tuần 9"
date: 2026-12-02
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9 (30/11/2026 - 04/12/2026 | Trạng thái: Tuần hiện tại - cập nhật 02/12/2026):

* Nắm vững vai trò của công cụ điều phối luồng công việc (**Workflow Orchestration**) với **Apache Airflow** và dịch vụ **Amazon MWAA (Managed Workflows for Apache Airflow)**.
* Hiểu cách xây dựng đường ống dữ liệu dưới dạng mã nguồn (**Data Pipelines as Code**) thông qua các đồ thị **DAGs (Directed Acyclic Graphs)**.
* Khởi chạy thực hành môi trường Apache Airflow cục bộ bằng Docker Compose và chuẩn hóa toàn bộ hệ thống Worklog 12 tuần theo đúng lịch học **Thứ 2 - Thứ 4 - Thứ 6**.
* Khởi động chính thức giai đoạn triển khai code dự án Workshop nhóm **GHN Logistics Analytics Platform** với vai trò **Member 2: Real-time Serving & State Machine Engineer**.

---

### Các đề mục kiến thức học & công việc trong tuần (Lịch học: Thứ 2 - Thứ 4 - Thứ 6):

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung tìm hiểu & Công việc thực hiện | Trạng thái & Sản phẩm |
| :---: | :--- | :--- | :--- |
| **Thứ 2**<br>(30/11) | **Workflow Orchestration & Lập trình DAGs Apache Airflow** | • **Vì sao Cron Job chưa đủ:** Quản lý phụ thuộc chéo (Dependencies), Retry tự động, Backfilling lịch sử; cấu trúc **DAG (Directed Acyclic Graph)** và các thành phần Airflow (Scheduler, Webserver, Celery Workers, MetaDatabase).<br>• **Lập trình DAGs:** Sử dụng Operators (`PythonOperator`, `BashOperator`, `S3CreateObjectOperator`), Sensors, XComs; định nghĩa `default_args`, `schedule_interval` và luồng `task_a >> [task_b, task_c] >> task_d`. | • **Đã hoàn thành (30/11)**<br>• [Apache Airflow Core Concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/index.html)<br>• [Authoring Airflow DAGs](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/fundamentals.html) |
| **Thứ 4**<br>(02/12) | **Amazon MWAA, Airflow Docker Local & Chuẩn hóa Worklog** | • **Amazon MWAA (Managed Airflow):** Dịch vụ Airflow quản lý toàn diện trên AWS, tự động co giãn Celery Worker, tích hợp IAM Role và CloudWatch Logs; triển khai DAGs, `requirements.txt` qua S3 Bucket.<br>• **Thực hành Docker Local:** Khởi chạy cụm Airflow cục bộ (`docker compose up -d`), viết DAG Python mẫu làm sạch dữ liệu xuất Parquet và theo dõi Graph View tại `http://localhost:8080`.<br>• **Cập nhật báo cáo (02/12):** Sắp xếp lại toàn bộ 12 tuần Worklog (song ngữ VI & EN) theo đúng lịch **Thứ 2 - Thứ 4 - Thứ 6**, gắn ngày thực tế đến tuần hiện tại và bật cấu hình hiển thị đầy đủ trên Hugo. | • **Đang hoàn thiện hôm nay (02/12)**<br>• [Amazon MWAA User Guide](https://docs.aws.amazon.com/mwaa/latest/userguide/what-is-mwaa.html)<br>• Hoàn tất chuẩn hóa 24 tệp Worklog trên website báo cáo |
| **Thứ 6**<br>(04/12) | **Khởi động Triển khai Workshop Nhóm & Chốt Contract Member 2** | • **Họp nhóm 5 thành viên (Nhóm HelloWorld):** Rà soát kiến trúc v5.0 của đề tài **GHN Logistics Analytics Platform** (Webhook-first, SQS FIFO, DynamoDB Serving, Athena v3 Iceberg Lakehouse).<br>• **Chốt kế hoạch Member 2:** Khóa hợp đồng dữ liệu (Data Contracts) đầu vào từ SQS FIFO và đầu ra ghi DynamoDB / Bronze Parquet với Techlead và Member 3, sẵn sàng lập trình module cốt lõi ở Tuần 10. | • **Kế hoạch (04/12)**<br>• Tài liệu `docs/PROPOSAL.md`, `docs/TEAM_TIMELINE.md`<br>• Checklist triển khai module Member 2 cho Tuần 10 |

---

### Tiêu chí & Năng lực cần đạt sau tuần 9:

1. **Lập trình DAGs thành thạo:** Tổ chức và viết mã nguồn Python điều phối các tác vụ ETL tự động có cơ chế retry và quản lý phụ thuộc.
2. **Sẵn sàng bước vào giai đoạn triển khai Workshop:** Nắm chắc kiến trúc tổng thể của GHN Logistics Analytics Platform và khóa toàn bộ hợp đồng dữ liệu cho module Member 2.
