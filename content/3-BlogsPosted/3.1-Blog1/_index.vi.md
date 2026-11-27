---
title: "AWS Glue - ETL Dành Cho Người Mới Bắt Đầu"
date: 2026-10-20
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---


* **Tác giả:** Nhóm HelloWorld
* **Ngày đăng bài:** 20/10/2026
* **Diễn đàn công bố:** [Cộng đồng AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2310454073052885/)

---

## 1. Khái niệm ETL và Thách thức trong Kỹ thuật Dữ liệu

Trong kỷ nguyên dữ liệu lớn (Big Data), mọi tổ chức đều đối mặt với bài toán thu thập dữ liệu từ nhiều nguồn khác nhau (cơ sở dữ liệu quan hệ, hệ thống ghi log máy chủ, tệp tin từ đối tác). Quy trình chuẩn để khai thác giá trị từ các nguồn này được gọi là **ETL (Extract - Transform - Load)**:

* **Extract (Trích xuất):** Đọc và thu nạp dữ liệu từ các nguồn ban đầu.
* **Transform (Chuyển đổi):** Làm sạch, lọc bản ghi lỗi, ép kiểu dữ liệu, chuẩn hóa định dạng và tổng hợp tính toán.
* **Load (Nạp dữ liệu):** Lưu trữ dữ liệu đã chuẩn hóa vào vùng dữ liệu đích (Data Lake hoặc Data Warehouse) để phục vụ báo cáo phân tích.

Khi khối lượng dữ liệu tăng từ vài Megabyte lên hàng trăm Gigabyte hoặc Terabyte, việc tự dựng và quản trị các cụm máy chủ Apache Spark truyền thống (như tự cài đặt cụm Hadoop/Spark trên máy chủ vật lý hay EC2) đòi hỏi chi phí bảo trì hạ tầng rất lớn. Để giải quyết triệt để vấn đề này, AWS cung cấp dịch vụ **AWS Glue**.

---

## 2. AWS Glue là gì?

**AWS Glue** là dịch vụ tích hợp dữ liệu không máy chủ (Serverless Data Integration Service) được quản lý toàn diện bởi AWS. Với AWS Glue, kỹ sư dữ liệu không cần phải quan tâm đến việc khởi tạo máy chủ, cài đặt hệ điều hành hay cấu hình cụm Spark.

### Các thành phần cốt lõi của AWS Glue:

1. **AWS Glue Data Catalog:** Kho lưu trữ siêu dữ liệu (Metadata) tập trung, tương thích hoàn toàn với Apache Hive Metastore. Data Catalog lưu trữ định nghĩa bảng, lược đồ (Schema) và vị trí vật lý của các tệp tin trên Amazon S3.
2. **AWS Glue Crawlers:** Các chương trình quét tự động duyệt qua các thư mục trên Amazon S3 để suy luận kiểu dữ liệu, tự động phát hiện phân vùng (Partitions) và tạo hoặc cập nhật bảng trong Data Catalog.
3. **AWS Glue ETL Jobs:** Môi trường thực thi các tác vụ chuyển đổi dữ liệu được viết bằng ngôn ngữ **Python** hoặc **PySpark**. Tác vụ tính toán được định lượng bằng đơn vị **DPU (Data Processing Unit)**, tự động co giãn theo dung lượng xử lý.
4. **Glue Studio:** Giao diện trực quan cho phép người dùng thiết kế các luồng ETL thông qua thao tác kéo thả (No-code/Low-code) kết hợp khả năng tùy biến mã nguồn Spark linh hoạt.

---

## 3. Quy trình Xây dựng một Job ETL Cơ bản trên AWS Glue

Quy trình chuẩn triển khai một tác vụ xử lý dữ liệu với AWS Glue bao gồm các bước sau:

### Bước 1: Chuẩn bị dữ liệu thô trên Amazon S3
Dữ liệu thô (Raw Data) được tải lên một S3 Bucket chỉ định, thường được lưu trữ dưới các định dạng phổ biến như CSV hoặc JSON.

### Bước 2: Chạy Glue Crawler để tạo Metadata
Khởi tạo một Crawler trỏ tới đường dẫn S3 của thư mục dữ liệu thô. Khi Crawler hoàn tất quá trình quét:
* Schema của dữ liệu (tên cột, kiểu dữ liệu String, Integer, Double...) sẽ được ghi nhận vào Data Catalog.
* Bảng dữ liệu có thể được truy vấn thử nghiệm ngay bằng Amazon Athena qua chuẩn SQL.

### Bước 3: Viết và cấu hình Glue ETL Job
Thiết lập tác vụ ETL trong AWS Glue Studio:
* **Nguồn (Data Source):** Đọc từ bảng Data Catalog vừa tạo.
* **Chuyển đổi (Transform):** Sử dụng các hàm xử lý dữ liệu của Glue DynamicFrame hoặc Spark DataFrame:
  * Loại bỏ các trường thông tin không cần thiết (`DropFields`).
  * Xử lý các giá trị bị khuyết hoặc ép kiểu dữ liệu (`ApplyMapping`).
  * Lọc các dòng dữ liệu không hợp lệ.
* **Đích (Data Target):** Ghi dữ liệu ra một S3 Bucket khác (Curated / Cleaned Zone) dưới định dạng tệp dạng cột **Apache Parquet** nén Snappy để tối ưu hóa hiệu năng truy vấn cho các hệ thống phía sau.

---

## 4. Ưu điểm nổi bật của AWS Glue

* **Không cần quản trị máy chủ (Serverless):** AWS tự động phân bổ tài nguyên, cấu hình cụm và giải phóng tài nguyên ngay khi job kết thúc.
* **Tối ưu chi phí:** Chỉ trả tiền cho số lượng DPU và thời gian thực thi thực tế (tính theo giây).
* **Tích hợp sâu rộng:** Tương thích tự nhiên với hệ sinh thái AWS bao gồm Amazon S3, Amazon Athena, Amazon Redshift và AWS Lake Formation.

---

## 5. Kết luận

AWS Glue là một công cụ mạnh mẽ giúp các kỹ sư dữ liệu rút ngắn đáng kể thời gian xây dựng và vận hành các đường ống dữ liệu quy mô lớn. Đối với người mới bắt đầu, việc làm chủ Glue Data Catalog, Crawler và các thao tác PySpark cơ bản là bước đệm quan trọng để phát triển năng lực chuyên sâu trên nền tảng đám mây AWS.
