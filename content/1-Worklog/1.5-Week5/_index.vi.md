---
title: "Worklog Tuần 5"
date: 2026-11-06
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5 (02/11/2026 - 06/11/2026 | Trạng thái: Đã hoàn thành):

* Nắm vững vai trò của siêu dữ liệu (**Metadata**) trong kiến trúc Data Lake và hiểu cơ chế hoạt động của **AWS Glue Data Catalog** (tương thích Apache Hive Metastore).
* Tìm hiểu **AWS Glue Crawlers**: Cơ chế tự động quét dữ liệu trên Amazon S3, suy luận lược đồ (Schema Inference) và cập nhật phân vùng.
* Khai thác sức mạnh truy vấn Serverless với **Amazon Athena**: Dùng chuẩn SQL ANSI truy vấn trực tiếp dữ liệu trên S3 mà không cần quản trị máy chủ.
* Nắm vững các kỹ thuật **Tối ưu hóa hiệu năng & Chi phí**: Phân vùng (Partitioning), định dạng cột (**Apache Parquet, ORC**) và nén dữ liệu (**Snappy**).
* Thực hành truy vấn file cục bộ với **DuckDB** trên máy cá nhân.

---

### Các đề mục kiến thức học & nghiên cứu trong tuần (Lịch học: Thứ 2 - Thứ 4 - Thứ 6):

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung tìm hiểu & Từ khóa cốt lõi | Tài liệu & Công cụ học tập đề xuất |
| :---: | :--- | :--- | :--- |
| **Thứ 2**<br>(02/11) | **Metadata, AWS Glue Data Catalog & Crawlers** | • **Metadata & Glue Data Catalog:** Siêu dữ liệu (Schema, kiểu dữ liệu, đường dẫn S3); cấu trúc `Database -> Tables -> Partitions` tương thích Hive Metastore dùng chung cho Athena, EMR, Redshift Spectrum và Glue ETL.<br>• **AWS Glue Crawlers & Schema Evolution:** Tự động quét tiền tố S3 tạo/cập nhật bảng; bộ phân tích Classifiers (CSV, JSON, Parquet, Avro, Custom Grok); xử lý biến đổi lược đồ khi dữ liệu phát sinh thêm cột mới. | • [AWS Glue Data Catalog Concepts](https://docs.aws.amazon.com/glue/latest/dg/components-key-concepts.html#catalog-architecture)<br>• [Defining Crawlers in AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html) |
| **Thứ 4**<br>(04/11) | **Amazon Athena Serverless & Tối ưu hiệu năng/chi phí** | • **Amazon Athena (Trino Engine):** Dịch vụ truy vấn SQL tương tác Serverless trên S3; mô hình tính phí $5 USD / 1 TB dữ liệu quét; cấu hình Workgroups và S3 Output Location.<br>• **Tối ưu hóa truy vấn:** So sánh CSV thô vs Apache Parquet nén Snappy (giảm 90-99% dung lượng quét); kỹ thuật **Partition Pruning** (`WHERE year='2026' AND month='11'`) và **Partition Projection** cho bảng có hàng triệu phân vùng. | • [Amazon Athena User Guide](https://docs.aws.amazon.com/athena/latest/ug/what-is.html)<br>• [Top 10 Performance Tuning Tips for Athena](https://aws.amazon.com/blogs/big-data/top-10-performance-tuning-tips-for-amazon-athena/)<br>• [Athena Partition Projection](https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html) |
| **Thứ 6**<br>(06/11) | **Thực hành DuckDB Local & Kiến trúc Data Querying** | • **Thực hành cục bộ với DuckDB:** Sử dụng DuckDB chạy câu lệnh SQL phân tích trực tiếp trên tệp CSV/Parquet cục bộ qua Python/CLI (`SELECT * FROM 'data/*.parquet' WHERE...`).<br>• **Tổng kết kiến trúc Querying:** Thiết kế luồng truy vấn chuẩn `S3 Data Lake (Parquet) -> Glue Data Catalog -> Amazon Athena -> BI Tools` và tổng hợp bộ quy tắc tối ưu chi phí cho Data Engineer. | • [DuckDB Documentation](https://duckdb.org/docs/)<br>• [Connecting Athena to BI Tools](https://docs.aws.amazon.com/athena/latest/ug/connect-with-jdbc.html) |

---

### Kết quả & Năng lực cần đạt sau tuần 5:

1. **Hiểu rõ kiến trúc Data Catalog:** Giải thích được mối quan hệ giữa dữ liệu trên S3, Glue Data Catalog và Athena Query Engine.
2. **Kỹ năng tối ưu hóa chi phí Big Data:** Hiểu rõ lý do phải chuyển đổi JSON/CSV sang Parquet và phân vùng dữ liệu để tối ưu chi phí truy vấn Athena.
3. **Thành thạo tư duy SQL phân tích:** Làm chủ câu lệnh DDL (`CREATE EXTERNAL TABLE`), hàm cửa sổ (Window Functions) và lọc phân vùng.
