---
title: "Worklog Tuần 8"
date: 2026-11-27
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Nắm vững kiến trúc kho dữ liệu đám mây (**Cloud Data Warehouse**) với **Amazon Redshift** và phiên bản không máy chủ **Amazon Redshift Serverless**.
* Hiểu sâu kiến trúc tính toán song song quy mô lớn (**MPP - Massively Parallel Processing**) và lưu trữ hướng cột (**Columnar Storage**).
* Làm chủ kỹ năng thiết kế mô hình dữ liệu phân tích: **Star Schema (Mô hình hình sao)** và **Snowflake Schema (Mô hình bông tuyết)** với các bảng Fact và Dimension.
* Tối ưu hóa hiệu năng truy vấn Redshift bằng cách cấu hình **Distribution Styles (AUTO, EVEN, KEY, ALL)** và **Sort Keys (Compound, Interleaved)**.
* Nắm vững quy trình nạp dữ liệu chuẩn với lệnh **`COPY` từ Amazon S3** và kỹ thuật truy vấn mở rộng với **Redshift Spectrum**.
* Rèn luyện tư duy thiết kế Data Warehouse cục bộ trên máy tính bằng **PostgreSQL** mà không cần tài khoản cloud.

---

### Các đề mục kiến thức cần học & nghiên cứu trong tuần:

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung cần tìm hiểu & Từ khóa cốt lõi | Tài liệu & Công cụ học tập đề xuất |
| :---: | :--- | :--- | :--- |
| **Thứ 6** | **Kiến trúc Amazon Redshift & MPP** | • **Bản chất Data Warehouse (OLAP vs OLTP):** Phân biệt cơ sở dữ liệu phân tích (ít ghi, đọc số lượng lớn bản ghi phức tạp) với database giao dịch (ghi liên tục từng dòng).<br>• **Kiến trúc MPP:** Chia nhỏ tác vụ chạy song song trên nhiều compute node.<br>• **Leader Node vs Compute Nodes:** Leader nhận query, biên dịch mã C++, phân bổ tác vụ xuống Compute Nodes. Compute Nodes chia thành các lát cắt (**Slices**) tương ứng với số lõi CPU.<br>• **Redshift Serverless:** Tự động điều chỉnh năng lực theo đơn vị RPU (Redshift Processing Unit). | • [Amazon Redshift Database Developer Guide](https://docs.aws.amazon.com/redshift/latest/dg/welcome.html)<br>• [Redshift Architecture Overview](https://docs.aws.amazon.com/redshift/latest/dg/c_high_level_system_architecture.html) |
| **Thứ 7** | **Mô hình hóa dữ liệu (Data Modeling)** | • **Bảng Fact:** Chứa các chỉ số đo lường định lượng (doanh thu, số lượng bán, thời gian giao dịch).<br>• **Bảng Dimension:** Chứa thông tin bối cảnh mô tả (khách hàng, sản phẩm, địa điểm, thời gian).<br>• **Star Schema vs Snowflake Schema:** Star schema được chuẩn hóa ít hơn (denormalized), tốc độ JOIN nhanh hơn, là lựa chọn ưu tiên số 1 cho Redshift.<br>• **Từ điển dữ liệu (SCD):** Slowly Changing Dimensions (SCD Type 1 - ghi đè vs SCD Type 2 - lưu lịch sử thay đổi). | • [Dimensional Modeling Guide (Kimball Group)](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/)<br>• [Star Schema Design on Redshift](https://docs.aws.amazon.com/redshift/latest/dg/c_designing-tables-best-practices.html) |
| **Thứ 2** | **Tối ưu hóa bảng: Distribution Styles** | • **Vấn đề Data Skew:** Khi dữ liệu phân bổ không đều làm 1 compute node bị quá tải trong khi các node khác rảnh rỗi.<br>• **4 kiểu phân tán (Distribution Styles):**<br>&emsp; + **AUTO:** Redshift tự động quản lý (bắt đầu bằng ALL, khi bảng lớn đổi sang EVEN).<br>&emsp; + **EVEN:** Phân bổ dữ liệu dạng round-robin đều nhau giữa các slices (thích hợp khi bảng không có khóa JOIN rõ ràng).<br>&emsp; + **KEY:** Phân bổ các dòng có cùng giá trị khóa vào cùng một slice (cực kỳ tối ưu khi JOIN bảng Fact lớn với bảng Fact khác trên cùng một cột ID).<br>&emsp; + **ALL:** Nhân bản toàn bộ bảng vào tất cả các node (áp dụng cho các bảng Dimension nhỏ dưới 3-5 triệu dòng). | • [Choosing a Distribution Style](https://docs.aws.amazon.com/redshift/latest/dg/t_Distributing_data.html)<br>• Video: Deep Dive into Redshift Distribution & Sort Keys |
| **Thứ 3** | **Tối ưu hóa sắp xếp: Sort Keys & Zone Maps** | • **Cơ chế Zone Maps:** Redshift lưu thông tin giá trị nhỏ nhất (MIN) và lớn nhất (MAX) của mỗi khối đĩa 1 MB.<br>• **Cắt giảm I/O với Sort Key:** Khi query có mệnh đề `WHERE sale_date = '2026-11-02'`, Redshift nhìn vào Zone Map và bỏ qua (skip) hàng triệu block đĩa không liên quan.<br>• **Compound Sort Key vs Interleaved Sort Key:** Compound tối ưu khi query lọc theo thứ tự cột từ trái sang phải; Interleaved đối xử bình đẳng với tất cả các cột trong khóa. | • [Choosing Sort Keys on Redshift](https://docs.aws.amazon.com/redshift/latest/dg/t_Sorting_data.html)<br>• [Redshift Best Practices for Table Design](https://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-tables.html) |
| **Thứ 4** | **Nạp dữ liệu hiệu năng cao: Lệnh COPY & Spectrum** | • **Vì sao cấm dùng lệnh INSERT hàng loạt:** Lệnh `INSERT` đi qua Leader Node và ghi tuần tự rất chậm.<br>• **Lệnh `COPY`:** Nạp dữ liệu song song trực tiếp từ các file trên Amazon S3 vào các slices của Redshift với tốc độ hàng chục GB/phút.<br>• **Redshift Spectrum:** Tính năng cho phép viết câu lệnh SQL JOIN trực tiếp giữa bảng nằm trong ổ cứng Redshift và dữ liệu dạng Parquet khổng lồ lưu trên S3 Data Lake. | • [Using the COPY Command in Redshift](https://docs.aws.amazon.com/redshift/latest/dg/r_COPY.html)<br>• [Getting Started with Amazon Redshift Spectrum](https://docs.aws.amazon.com/redshift/latest/dg/c-getting-started-using-spectrum.html) |
| **Thứ 5** | **Thực hành thiết kế Star Schema Local & Tổng kết** | • Cài đặt **PostgreSQL** trên máy tính (hoặc chạy Postgres Docker container).<br>• Viết file script SQL `.sql` tạo bảng `dim_customer`, `dim_product`, `dim_date` và `fact_orders`.<br>• Nạp dữ liệu mẫu bằng lệnh `\copy` và viết các câu lệnh truy vấn báo cáo doanh thu đa chiều kèm hàm phân tích `ROW_NUMBER()`, `DENSE_RANK()`, `SUM() OVER()`. | • [PostgreSQL Official Documentation](https://www.postgresql.org/docs/)<br>• Thực hành: Viết DDL và SQL analytics trên Postgres local |

---

### Tiêu chí & Năng lực cần đạt sau tuần 8:

1. **Thành thạo kỹ thuật mô hình hóa Data Warehouse:** Thiết kế chuẩn xác mô hình Star Schema cho một bài toán kinh doanh cụ thể.
2. **Làm chủ tối ưu hóa Redshift:** Biết cách chọn kiểu phân phối (DISTSTYLE KEY/ALL/EVEN) và SORTKEY để triệt tiêu thời gian mạng shuffle và scan disk.
3. **Thành thạo nạp và truy vấn lai:** Hiểu rõ cơ chế nạp dữ liệu tốc độ cao qua lệnh `COPY` và cách kết hợp S3 Data Lake với Redshift Spectrum.
