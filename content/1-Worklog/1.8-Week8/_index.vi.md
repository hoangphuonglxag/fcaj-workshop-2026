---
title: "Worklog Tuần 8"
date: 2026-11-27
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8 (23/11/2026 - 27/11/2026 | Trạng thái: Đã hoàn thành):

* Nắm vững kiến trúc kho dữ liệu đám mây (**Cloud Data Warehouse**) với **Amazon Redshift** và phiên bản không máy chủ **Amazon Redshift Serverless**.
* Hiểu sâu kiến trúc tính toán song song quy mô lớn (**MPP - Massively Parallel Processing**) và lưu trữ hướng cột (**Columnar Storage**).
* Làm chủ kỹ năng thiết kế mô hình dữ liệu phân tích: **Star Schema**, **Snowflake Schema**, **Distribution Styles** và **Sort Keys**.
* Thực hành thiết kế Star Schema cục bộ bằng **PostgreSQL** và lệnh nạp song song **`COPY`** / **Redshift Spectrum**.
* Hoàn thiện và cập nhật tài liệu báo cáo thực tập giai đoạn giữa kỳ (Proposal GHN, sơ đồ kiến trúc, 3 bài Blogs, 2 bài thu hoạch Events, Feedback) lên GitHub Pages.

---

### Các đề mục kiến thức học & công việc trong tuần (Lịch học: Thứ 2 - Thứ 4 - Thứ 6):

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung tìm hiểu & Công việc thực hiện | Tài liệu & Kết quả đạt được |
| :---: | :--- | :--- | :--- |
| **Thứ 2**<br>(23/11) | **Kiến trúc Amazon Redshift (MPP) & Data Modeling** | • **OLAP vs OLTP & Kiến trúc MPP:** Phân biệt Leader Node và Compute Nodes (chia thành các **Slices**); tự động co giãn năng lực theo đơn vị RPU trên **Redshift Serverless**.<br>• **Mô hình hóa dữ liệu phân tích:** Bảng Fact vs Bảng Dimension; ưu thế của **Star Schema** so với Snowflake Schema trên Redshift; xử lý thay đổi dữ liệu chậm **SCD Type 1 & Type 2**. | • [Amazon Redshift Developer Guide](https://docs.aws.amazon.com/redshift/latest/dg/welcome.html)<br>• [Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) |
| **Thứ 4**<br>(25/11) | **Tối ưu bảng Redshift: Distribution Styles, Sort Keys & Zone Maps** | • **Distribution Styles (Chống Data Skew):** Phân tích 4 chế độ phân tán **AUTO**, **EVEN**, **KEY** và **ALL**.<br>• **Sort Keys & Zone Maps:** Cơ chế lưu MIN/MAX theo từng block đĩa 1 MB giúp bỏ qua hàng triệu block không liên quan; phân biệt **Compound Sort Key** và **Interleaved Sort Key**.<br>• **Cập nhật báo cáo:** Bắt đầu tổng hợp thông tin 2 sự kiện thực tế (**4-EventParticipated**) và 3 bài blog kỹ thuật (**3-BlogsPosted**). | • [Choosing a Distribution Style](https://docs.aws.amazon.com/redshift/latest/dg/t_Distributing_data.html)<br>• [Choosing Sort Keys on Redshift](https://docs.aws.amazon.com/redshift/latest/dg/t_Sorting_data.html) |
| **Thứ 6**<br>(27/11) | **Lệnh COPY, Redshift Spectrum & Triển khai Báo cáo Hugo** | • **Nạp dữ liệu & Thực hành PostgreSQL:** Tìm hiểu lệnh **`COPY`** song song từ S3 và **Redshift Spectrum**; khởi chạy PostgreSQL cục bộ tạo Star Schema (`dim_customer`, `dim_product`, `dim_date`, `fact_orders`).<br>• **Cập nhật & Deploy Báo cáo Thực tập (27/11):** Vẽ và nhúng sơ đồ kiến trúc `architechture_proposal.png` cho đề tài **GHN Logistics Analytics Platform**, hoàn thiện mục **2-Proposal**, **4-EventParticipated** (kèm ảnh check-in Watch Party Bitexco & AWS AI Community Day), **5.1-Workshop-overview**, **6-Self-evaluation**, **7-Feedback**, sửa lỗi CI Hugo v0.134 và push lên GitHub Pages. | • [Using COPY in Redshift](https://docs.aws.amazon.com/redshift/latest/dg/r_COPY.html)<br>• Website báo cáo triển khai thành công trên GitHub Pages (commit `e40c81a`) |

---

### Tiêu chí & Năng lực cần đạt sau tuần 8:

1. **Thành thạo mô hình hóa Data Warehouse:** Thiết kế chuẩn xác mô hình Star Schema và chọn đúng `DISTSTYLE` / `SORTKEY` trên Redshift.
2. **Hoàn thiện bộ tài liệu báo cáo giữa kỳ:** Đồng bộ song ngữ toàn bộ tài liệu Proposal, Blogs, Events và triển khai CI/CD GitHub Pages xanh 100%.
