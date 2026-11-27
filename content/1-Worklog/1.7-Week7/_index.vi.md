---
title: "Worklog Tuần 7"
date: 2026-11-20
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Nắm vững kiến trúc xử lý dữ liệu hàng loạt (**Batch ETL Processing**) trên môi trường Serverless với **AWS Glue ETL**.
* Hiểu cách AWS Glue trừu tượng hóa và tối ưu hóa **Apache Spark** thông qua đơn vị tính toán **DPU (Data Processing Unit)**.
* Phân biệt cấu trúc dữ liệu độc quyền **AWS Glue DynamicFrame** và **Apache Spark DataFrame standard**.
* Khắc phục vấn đề kinh điển trong Big Data: **Small Files Problem** trên Amazon S3 bằng các kỹ thuật `.coalesce()` và `.repartition()`.
* Tìm hiểu cơ chế xử lý gia tăng (**Glue Job Bookmarks**) để chỉ xử lý dữ liệu mới phát sinh trong lần chạy tiếp theo.
* Tìm hiểu xu hướng Data Lakehouse hiện đại với **Apache Iceberg** trên AWS Glue.
* Cài đặt và thực hành viết script **PySpark** trực tiếp trên máy tính cá nhân mà không cần tài khoản AWS.

---

### Các đề mục kiến thức cần học & nghiên cứu trong tuần:

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung cần tìm hiểu & Từ khóa cốt lõi | Tài liệu & Công cụ học tập đề xuất |
| :---: | :--- | :--- | :--- |
| **Thứ 6** | **Kiến trúc AWS Glue ETL & DPU** | • **Bản chất Glue ETL:** Môi trường chạy Apache Spark hoàn toàn Serverless (khởi động nhanh, tự động mở rộng theo tải).<br>• **Đơn vị DPU (Data Processing Unit):** 1 DPU tương đương 4 vCPUs và 16 GB RAM.<br>• **Các loại Worker:** G.1X (1 DPU), G.2X (2 DPU cho tác vụ nặng RAM/ML), G.4X / G.8X, Standard (legacy).<br>• **Mô hình chi phí:** Tính tiền theo số lượng DPU nhân với thời gian chạy (tính theo giây). | • [AWS Glue ETL Architecture](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl.html)<br>• [Understanding AWS Glue Worker Types](https://docs.aws.amazon.com/glue/latest/dg/add-job.html#worker-types) |
| **Thứ 7** | **Spark DataFrame vs Glue DynamicFrame** | • **Spark DataFrame:** Yêu cầu schema cố định, chặt chẽ (strict schema). Nếu gặp trường dữ liệu xung đột (lúc là int, lúc là string) sẽ dễ bị crash.<br>• **Glue DynamicFrame:** Cấu trúc tự thích ứng kiểu dữ liệu (DynamicRecord).<br>• **Các phép biến đổi tích hợp:** `ResolveChoice` (xử lý kiểu dữ liệu xung đột), `DropNullFields`, `ApplyMapping` (đổi tên cột và ép kiểu nhanh chóng). | • [Working with DynamicFrames](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-crawler-pyspark-extensions-dynamic-frame.html)<br>• Chuyển đổi qua lại: `toDF()` và `fromDF()` |
| **Thứ 2** | **Xử lý gia tăng: Glue Job Bookmarks** | • **Khái niệm Job Bookmarks:** Cơ chế của AWS Glue để ghi nhớ trạng thái các file trên S3 đã được đọc ở lần chạy trước.<br>• **3 trạng thái cấu hình:** *Enable* (chỉ đọc file mới tải lên S3), *Disable* (luôn đọc lại toàn bộ thư mục), *Pause* (giữ nguyên mốc checkpoint cũ).<br>• **Ứng dụng:** Xây dựng đường ống ETL hàng ngày chỉ nạp dữ liệu gia tăng (Incremental Data Loading) mà không lo bị trùng lặp bản ghi. | • [Tracking Processed Data Using Job Bookmarks](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html)<br>• Lưu ý: Điều kiện để Bookmark hoạt động trên định dạng file S3 |
| **Thứ 3** | **Giải quyết Small Files Problem & Partitioning** | • **Vấn đề tệp nhỏ (Small Files Problem):** Khi streaming hoặc IoT sinh ra hàng chục ngàn file nhỏ vài chục KB trên S3, làm chậm tốc độ đọc của Spark và Athena nghiêm trọng.<br>• **Kỹ thuật tối ưu:**<br>&emsp; + Dùng `.coalesce(n)` hoặc `.repartition(n)` để gộp file trước khi ghi ra S3.<br>&emsp; + Dùng thuộc tính `groupFiles: "inPartition"` trong AWS Glue để gộp các file nhỏ thành 1 split tính toán.<br>• **Ghi file chuẩn:** Xuất dữ liệu ra S3 định dạng Parquet kèm partition cột. | • [Handling Small Files Problem on AWS Glue](https://aws.amazon.com/blogs/big-data/load-data-into-amazon-s3-using-aws-glue-and-mitigate-the-small-file-problem/)<br>• [Spark Coalesce vs Repartition Guide](https://spark.apache.org/docs/latest/api/python/) |
| **Thứ 4** | **Thực hành PySpark Local không cần thẻ** | • **Cài đặt môi trường:** Cài đặt Java JDK 11/17 và cài PySpark bằng lệnh `pip install pyspark` trên máy tính.<br>• **Viết script PySpark:**<br>&emsp; + Tạo `SparkSession.builder.appName("LocalETL").getOrCreate()`.<br>&emsp; + Đọc file CSV thô, lọc bỏ dòng null, chuyển đổi kiểu ngày tháng, tính toán doanh thu tổng.<br>&emsp; + Lưu kết quả ra ổ đĩa dưới dạng partitioned Parquet: `.write.partitionBy("year").parquet(...)`. | • [PySpark Getting Started](https://spark.apache.org/docs/latest/api/python/getting_started/index.html)<br>• Bài tập mẫu: Viết ETL chuyển đổi dữ liệu bán hàng từ CSV sang Parquet bằng PySpark |
| **Thứ 5** | **Modern Lakehouse: Apache Iceberg & Tổng kết** | • **Khái niệm Apache Iceberg:** Bảng mở (Open Table Format) mang các tính năng của Database (ACID Transactions, Time Travel, Schema Evolution) lên Data Lake S3.<br>• **Hỗ trợ của AWS:** Glue và Athena hỗ trợ đọc ghi Iceberg nguyên bản.<br>• Tổng hợp kiến thức và xây dựng checklist tối ưu hóa hiệu năng một Glue ETL Job. | • [Using Apache Iceberg with AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-format-iceberg.html) |

---

### Tiêu chí & Năng lực cần đạt sau tuần 7:

1. **Thành thạo tư duy biến đổi dữ liệu (ETL):** Nắm vững các bước Extract (đọc S3/Database) -> Transform (làm sạch, ép kiểu, aggregate) -> Load (ghi Parquet chuẩn partition vào Curated Zone).
2. **Kỹ năng giải quyết bài toán Big Data:** Hiểu rõ tác hại của Small Files và biết cách kiểm soát số lượng tệp đầu ra khi ghi dữ liệu lớn.
3. **Lập trình PySpark cơ bản:** Tự tin đọc hiểu và viết được các phép biến đổi DataFrame thông dụng bằng PySpark.
