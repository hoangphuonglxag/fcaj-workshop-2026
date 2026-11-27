---
title: "Worklog Tuần 9"
date: 2026-12-04
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Nắm vững vai trò của công cụ điều phối luồng công việc (**Workflow Orchestration**) trong kỹ thuật dữ liệu với **Apache Airflow** và dịch vụ **Amazon MWAA (Managed Workflows for Apache Airflow)**.
* Hiểu cách định nghĩa và quản lý các đường ống dữ liệu dưới dạng mã nguồn (**Data Pipelines as Code**) thông qua các đồ thị **DAGs (Directed Acyclic Graphs)**.
* Bắt đầu khởi động dự án Workshop nhóm: Thống nhất **Proposal GHN Logistics Analytics Platform** và tiếp nhận phân công nhiệm vụ **Member 2: Real-time Serving & State Machine Engineer**.
* Thiết lập môi trường chạy thử nghiệm Apache Airflow bằng Docker Compose cục bộ trên máy tính cá nhân.

---

### Các đề mục kiến thức cần học & nghiên cứu trong tuần:

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung cần tìm hiểu & Từ khóa cốt lõi | Tài liệu & Công cụ học tập đề xuất |
| :---: | :--- | :--- | :--- |
| **Thứ 6** | **Tổng quan Workflow Orchestration** | • **Vì sao Cron Job là chưa đủ:** Khi có nhiều tác vụ phụ thuộc chéo nhau (Dependencies, Retry tự động, Backfilling lịch sử).<br>• **Khái niệm DAG (Directed Acyclic Graph):** Đồ thị có hướng không chu trình biểu diễn luồng thực thi dữ liệu.<br>• **Cấu trúc Apache Airflow:** Scheduler, Webserver, Celery Workers, MetaDatabase và Message Queue. | • [Data Orchestration Fundamentals](https://aws.amazon.com/what-is/data-orchestration/)<br>• [Apache Airflow Core Concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/index.html) |
| **Thứ 7** | **Lập trình DAGs trên Apache Airflow** | • **Các thành phần trong DAG:** Operators (PythonOperator, BashOperator, S3CreateObjectOperator), Sensors (chờ file S3 xuất hiện), XComs (trao đổi metadata giữa các task).<br>• **Cú pháp định nghĩa quan hệ:** Khai báo `default_args`, lịch chạy `schedule_interval` và cú pháp quan hệ `task_a >> [task_b, task_c] >> task_d`. | • [Authoring Airflow DAGs Guide](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/fundamentals.html)<br>• [Airflow AWS Provider Package](https://airflow.apache.org/docs/apache-airflow-providers-amazon/stable/index.html) |
| **Thứ 2** | **Amazon MWAA (Managed Airflow trên AWS)** | • **Bản chất MWAA:** Dịch vụ triển khai Airflow được AWS quản lý toàn diện, tự động mở rộng Celery Worker, tích hợp IAM Role và CloudWatch Logs.<br>• **Cơ chế triển khai:** Lưu trữ file DAGs, file thư viện `requirements.txt` và `plugins.zip` trong một S3 Bucket chỉ định. | • [Amazon MWAA User Guide](https://docs.aws.amazon.com/mwaa/latest/userguide/what-is-mwaa.html)<br>• [Best Practices for Amazon MWAA](https://docs.aws.amazon.com/mwaa/latest/userguide/best-practices.html) |
| **Thứ 3** | **Khởi động Dự án Workshop Nhóm** | • Họp nhóm 5 thành viên: Phân tích kiến trúc v5.0 của đề tài **GHN Logistics Analytics Platform**.<br>• Nhận bàn giao vai trò **Member 2**: Phụ trách module Serving và máy trạng thái xử lý luồng sự kiện đơn hàng ghi vào DynamoDB.<br>• Thống nhất các tài liệu hợp đồng giao tiếp (Contracts) với Techlead và các thành viên. | • Tài liệu dự án nhóm: `docs/PROPOSAL.md` và `docs/TEAM_TIMELINE.md`. |
| **Thứ 4** | **Thực hành chạy Airflow Docker Local** | • Tải file `docker-compose.yaml` chuẩn của Apache Airflow từ trang chủ.<br>• Khởi chạy cụm Airflow cục bộ bằng lệnh `docker compose up -d`.<br>• Viết một DAG mẫu bằng Python: Tải dữ liệu, làm sạch bằng Pandas và ghi ra file Parquet; quan sát Graph View trên Web UI `http://localhost:8080`. | • [Running Airflow in Docker Guide](https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html)<br>• Thực hành viết DAG Python cục bộ |
| **Thứ 5** | **Tổng kết tuần & Kế hoạch tuần 10** | • Đánh giá kết quả học tập Airflow và chốt kế hoạch bắt tay vào lập trình module Member 2 trong bài Workshop nhóm ở Tuần 10. | • Báo cáo tiến độ tuần 9. |

---

### Tiêu chí & Năng lực cần đạt sau tuần 9:

1. **Lập trình DAGs thành thạo:** Hiểu cách tổ chức và viết mã nguồn Python để điều phối các tác vụ ETL tự động với cơ chế xử lý lỗi và retry.
2. **Khởi động dự án nhóm suôn sẻ:** Nắm vững cấu trúc tổng thể của bài Workshop và vị trí module của mình trong hệ thống.
