---
title: "Worklog Tuần 7"
date: 2026-11-20
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7 (16/11/2026 - 20/11/2026 | Trạng thái: Đã hoàn thành):

* Nắm vững kiến trúc xử lý dữ liệu hàng loạt (**Batch ETL Processing**) trên môi trường Serverless với **AWS Glue ETL** và **Apache Spark**.
* Hiểu đơn vị tính toán **DPU (Data Processing Unit)** và phân biệt cấu trúc **AWS Glue DynamicFrame** với **Apache Spark DataFrame**.
* Khắc phục **Small Files Problem** trên Amazon S3 bằng `.coalesce()`, `.repartition()` và cơ chế xử lý gia tăng **Glue Job Bookmarks**.
* Tìm hiểu định dạng bảng mở **Apache Iceberg** trên AWS Glue và thực hành viết script **PySpark** cục bộ trên máy cá nhân.
* Tham dự sự kiện cộng đồng **AWS AI Community Day 2026** (Thứ Bảy, 21/11/2026) để giao lưu định hướng nghề nghiệp cùng CTO Nguyễn Hoàng Hải và sinh viên các trường đại học.

---

### Các đề mục kiến thức học & hoạt động trong tuần (Lịch học: Thứ 2 - Thứ 4 - Thứ 6):

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung tìm hiểu & Hoạt động thực hiện | Tài liệu & Kết quả đạt được |
| :---: | :--- | :--- | :--- |
| **Thứ 2**<br>(16/11) | **Kiến trúc AWS Glue ETL, DPU & DynamicFrame** | • **AWS Glue ETL & DPU:** Môi trường chạy Apache Spark Serverless; 1 DPU = 4 vCPUs + 16 GB RAM; phân biệt Worker types (`G.1X`, `G.2X`, `G.4X`); mô hình tính phí theo DPU-giờ (làm tròn theo giây).<br>• **Spark DataFrame vs Glue DynamicFrame:** So sánh schema nghiêm ngặt với cấu trúc tự thích ứng `DynamicRecord`; các phép biến đổi `ResolveChoice`, `DropNullFields`, `ApplyMapping` và chuyển đổi qua lại `toDF()` / `fromDF()`. | • [AWS Glue ETL Architecture](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl.html)<br>• [Working with DynamicFrames](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-crawler-pyspark-extensions-dynamic-frame.html) |
| **Thứ 4**<br>(18/11) | **Glue Bookmarks, Small Files & Tham dự AWS AI Community Day** | • **Glue Job Bookmarks & Small Files Problem:** Cơ chế ghi nhớ file đã đọc (*Enable / Disable / Pause*) phục vụ nạp gia tăng; tối ưu gộp file nhỏ trên S3 bằng `.coalesce()`, `.repartition()` và thuộc tính `groupFiles: "inPartition"`.<br>• **Sự kiện AWS AI Community Day 2026 (Thứ Bảy, 21/11/2026):** Lắng nghe chia sẻ định hướng nghề nghiệp từ CTO Nguyễn Hoàng Hải, giao lưu cùng đại diện sinh viên 4 trường đại học (HCMUTE, UEH, SGU, HUFLIT) và tham gia minigame nhận quà lưu niệm AWS. | • [AWS Glue Job Bookmarks](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html)<br>• [Handling Small Files on AWS Glue](https://aws.amazon.com/blogs/big-data/load-data-into-amazon-s3-using-aws-glue-and-mitigate-the-small-file-problem/)<br>• Bài thu hoạch Event 2 |
| **Thứ 6**<br>(20/11) | **Thực hành PySpark Local & Apache Iceberg Lakehouse** | • **Thực hành PySpark cục bộ:** Cài đặt Java JDK & `pip install pyspark`; viết script tạo `SparkSession`, đọc CSV thô, lọc null, ép kiểu, tính tổng doanh thu và xuất partitioned Parquet (`.write.partitionBy("year").parquet(...)`).<br>• **Modern Lakehouse với Apache Iceberg:** Tìm hiểu định dạng bảng mở mang lại giao dịch ACID, Time Travel và Schema Evolution trực tiếp trên S3; tổng hợp checklist tối ưu hiệu năng Glue ETL Job. | • [PySpark Getting Started](https://spark.apache.org/docs/latest/api/python/getting_started/index.html)<br>• [Using Apache Iceberg with AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-format-iceberg.html) |

---

### Tiêu chí & Năng lực cần đạt sau tuần 7:

1. **Thành thạo tư duy biến đổi dữ liệu (ETL):** Nắm vững quy trình Extract -> Transform -> Load xuất Parquet phân vùng vào Curated Zone.
2. **Kỹ năng tối ưu Big Data:** Hiểu tác hại của Small Files, biết áp dụng Glue Job Bookmarks và kiểm soát số lượng tệp đầu ra.
3. **Lập trình PySpark cơ bản:** Tự tin đọc hiểu và triển khai các phép biến đổi DataFrame phổ biến bằng PySpark.
