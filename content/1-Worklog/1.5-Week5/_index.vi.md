---
title: "Worklog Tuần 5"
date: 2026-11-06
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Nắm vững vai trò của siêu dữ liệu (**Metadata**) trong kiến trúc Data Lake và hiểu cơ chế hoạt động của **AWS Glue Data Catalog** (kho lưu trữ tương thích Apache Hive Metastore).
* Tìm hiểu **AWS Glue Crawlers**: Cơ chế tự động quét dữ liệu trên Amazon S3, phát hiện định dạng, suy luận lược đồ (Schema Inference) và cập nhật phân vùng.
* Khai thác sức mạnh truy vấn Serverless với **Amazon Athena**: Dùng chuẩn SQL ANSI để truy vấn phân tích trực tiếp trên các tệp tin lưu trữ tại S3 mà không cần tạo máy chủ hay nạp vào Database.
* Nắm vững các kỹ thuật **Tối ưu hóa hiệu năng & Chi phí** trong truy vấn dữ liệu: Phân vùng (Partitioning), định dạng tệp dạng cột (**Apache Parquet, ORC**) và nén dữ liệu (**Snappy**).
* Tìm hiểu giải pháp truy vấn file cục bộ với **DuckDB** trên máy tính cá nhân để rèn luyện tư duy phân tích dữ liệu dạng cột không cần thẻ tín dụng.

---

### Các đề mục kiến thức cần học & nghiên cứu trong tuần:

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung cần tìm hiểu & Từ khóa cốt lõi | Tài liệu & Công cụ học tập đề xuất |
| :---: | :--- | :--- | :--- |
| **Thứ 6** | **Metadata & AWS Glue Data Catalog** | • **Khái niệm Metadata:** Data about data (Schema, kiểu dữ liệu, đường dẫn file S3, số lượng bản ghi).<br>• **Glue Data Catalog:** Kho lưu trữ metadata trung tâm, đóng vai trò như một Apache Hive Metastore trên Cloud.<br>• **Cấu trúc Catalog:** Database -> Tables -> Partitions. Đóng vai trò là cầu nối để Athena, EMR, Redshift Spectrum và Glue ETL cùng hiểu chung một cấu trúc dữ liệu. | • [AWS Glue Data Catalog Concepts](https://docs.aws.amazon.com/glue/latest/dg/components-key-concepts.html#catalog-architecture)<br>• [Hive Metastore vs AWS Glue Catalog](https://aws.amazon.com/blogs/big-data/) |
| **Thứ 7** | **AWS Glue Crawlers & Schema Evolution** | • **Bản chất Glue Crawler:** Tác vụ quét định kỳ các tiền tố (Prefixes) trên S3 để tự động tạo và cập nhật bảng.<br>• **Bộ phân tích (Classifiers):** Hỗ trợ nhận diện tự động CSV, JSON, Parquet, Avro, XML hoặc viết Custom Grok Classifier.<br>• **Xử lý biến đổi lược đồ (Schema Evolution):** Cách Crawler xử lý khi file mới có thêm cột hoặc thay đổi kiểu dữ liệu (Update table definition / Add new partitions). | • [Defining Crawlers in AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html)<br>• Video: How Glue Crawlers populate Data Catalog |
| **Thứ 2** | **Truy vấn Serverless với Amazon Athena** | • **Bản chất Amazon Athena:** Dịch vụ truy vấn phân tích tương tác (Interactive Query) hoàn toàn Serverless, phát triển dựa trên Presto / Trino.<br>• **Mô hình tính phí của Athena:** $5 USD cho mỗi 1 TB dữ liệu được quét (Scanned Data). Dữ liệu trả về không bị tính phí.<br>• **Cấu hình Workgroups & Query Results:** Bắt buộc cấu hình một S3 bucket riêng để lưu kết quả thực thi truy vấn (Output Location). | • [Amazon Athena User Guide](https://docs.aws.amazon.com/athena/latest/ug/what-is.html)<br>• [SQL Reference for Athena (Trino Engine)](https://docs.aws.amazon.com/athena/latest/ug/ddl-sql-reference.html) |
| **Thứ 3** | **Tối ưu hóa hiệu năng & Chi phí Athena** | • **Tác động của định dạng lưu trữ:** So sánh truy vấn trên file CSV thô vs file Apache Parquet (giảm tới 90-99% dữ liệu quét nhờ đọc theo cột và nén Snappy).<br>• **Partition Pruning:** Cách mệnh đề `WHERE year = '2026' AND month = '11'` giúp Athena chỉ đọc đúng thư mục con thay vì quét toàn bộ bucket.<br>• **Partition Projection:** Kỹ thuật tăng tốc độ query đối với các bảng có hàng triệu partition mà không cần chạy Crawler để cập nhật. | • [Top 10 Performance Tuning Tips for Amazon Athena](https://aws.amazon.com/blogs/big-data/top-10-performance-tuning-tips-for-amazon-athena/)<br>• [Athena Partition Projection Guide](https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html) |
| **Thứ 4** | **Thực hành truy vấn Local với DuckDB** | • **Khái niệm DuckDB:** "SQLite dành cho Analytics" — công cụ truy vấn SQL dạng cột chạy ngay trong môi trường Python/CLI cục bộ.<br>• **Thực hành phân tích:** Dùng DuckDB chạy câu lệnh SQL trực tiếp trên các file CSV và Parquet trên ổ cứng máy tính mà không cần cài đặt database server phức tạp: `SELECT * FROM 'data/*.parquet' WHERE...` | • [DuckDB Documentation](https://duckdb.org/docs/)<br>• Thực hành Python: Phân tích file Parquet bằng thư viện `duckdb` |
| **Thứ 5** | **Thiết kế kiến trúc Data Querying & Tổng kết** | • Thiết kế luồng truy vấn dữ liệu nhanh: S3 Data Lake (Parquet partitions) -> Glue Data Catalog -> Amazon Athena -> Kết nối tới công cụ BI.<br>• Tổng hợp bộ quy tắc tối ưu hóa chi phí cho một Data Engineer khi làm việc với Athena & S3. | • [Connecting Athena to BI Tools](https://docs.aws.amazon.com/athena/latest/ug/connect-with-jdbc.html) |

---

### Kết quả & Năng lực cần đạt sau tuần 5:

1. **Hiểu rõ kiến trúc Data Catalog:** Giải thích được mối quan hệ giữa file trên S3, Glue Data Catalog và Athena Query Engine.
2. **Kỹ năng tối ưu hóa chi phí Big Data:** Biết cách giải thích lý do tại sao phải convert từ JSON/CSV sang Parquet và phân vùng dữ liệu để tiết kiệm chi phí truy vấn Athena.
3. **Thành thạo tư duy SQL phân tích:** Làm chủ các câu lệnh DDL (`CREATE EXTERNAL TABLE`), các hàm phân tích cửa sổ và kỹ thuật lọc partition.
