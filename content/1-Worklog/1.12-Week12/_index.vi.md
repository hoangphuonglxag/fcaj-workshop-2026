---
title: "Worklog Tuần 12"
date: 2026-12-25
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Hoàn thiện toàn diện **Báo cáo thực tập (Internship Report)** trên website Hugo, đảm bảo đầy đủ các chương mục chuẩn quy cách.
* Tổng kết đồ án thực tập **End-to-End Cloud Data Platform**, hoàn tất tài liệu kỹ thuật chi tiết cho phần **Workshop (Mục 5)**.
* Rà soát và hoàn thiện các bài viết blog kỹ thuật (**3-BlogsPosted**) và danh sách sự kiện đã tham gia (**4-EventParticipated**).
* Thực hiện tự đánh giá kết quả thực tập (**6-Self-evaluation**) và chia sẻ đóng góp ý kiến cải tiến chương trình (**7-Feedback**).
* Chuẩn bị slide báo cáo, diễn tập thuyết trình và bảo vệ báo cáo thực tập trước Mentor và hội đồng FCAJ.

---

### Các đề mục công việc triển khai trong tuần tổng kết:

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung công việc & Kế hoạch thực hiện | Sản phẩm đầu ra cần đạt được |
| :---: | :--- | :--- | :--- |
| **Thứ 6** | **Tích hợp End-to-End Capstone Project** | • Xâu chuỗi toàn bộ pipeline dữ liệu đã học:<br>&emsp; + **Ingestion Layer:** Thu thập dữ liệu từ file/sensor mô phỏng.<br>&emsp; + **Storage Layer:** S3 Data Lake (Bronze -> Silver -> Gold zones).<br>&emsp; + **Processing Layer:** Script PySpark / Glue ETL làm sạch và nén Parquet.<br>&emsp; + **Analytics Layer:** Athena query và bảng mô hình Star Schema trên Redshift.<br>&emsp; + **Orchestration:** Luồng DAGs tự động hóa.<br>• Kiểm thử luồng dữ liệu thông suốt từ đầu vào đến báo cáo cuối cùng. | • Hoàn thiện mã nguồn pipeline và sơ đồ kiến trúc tổng thể (Architecture Diagram). |
| **Thứ 7** | **Biên soạn tài liệu kỹ thuật Workshop** | • Soạn thảo nội dung mục **5-Workshop** trong báo cáo thực tập Hugo:<br>&emsp; + Giới thiệu bối cảnh bài toán và giải pháp kiến trúc.<br>&emsp; + Hướng dẫn từng bước (Step-by-step Lab Guide) kèm ảnh chụp cấu hình hoặc code snippets.<br>&emsp; + Hướng dẫn kiểm thử kết quả và quy trình dọn dẹp tài nguyên (Cleanup Guide). | • Bộ bài viết Workshop hoàn chỉnh gồm các mục 5.1 đến 5.6 trên website Hugo. |
| **Thứ 2** | **Hoàn thiện Blogs & Sự kiện tham gia** | • Rà soát và cập nhật mục **3-BlogsPosted**: Đăng tải các bài viết chia sẻ kỹ thuật về AWS Data Engineering (ví dụ: Tối ưu chi phí S3 với Parquet, Hướng dẫn xây dựng Data Lake bằng Athena & Glue).<br>• Cập nhật mục **4-EventParticipated**: Tóm tắt kiến thức thu hoạch được từ các buổi AWS Community Day, Tech Talk, hoặc FCAJ Webinar. | • Cập nhật đầy đủ nội dung mục 3 và mục 4 trên website báo cáo. |
| **Thứ 3** | **Tự đánh giá & Đóng góp ý kiến** | • Viết nội dung mục **6-Self-evaluation**:<br>&emsp; + Đánh giá mức độ hoàn thành so với mục tiêu ban đầu.<br>&emsp; + Những kỹ năng mềm và kỹ năng kỹ thuật đã tiến bộ vượt bậc.<br>&emsp; + Các điểm còn hạn chế và định hướng phát triển bản thân.<br>• Viết nội dung mục **7-Feedback**: Chia sẻ cảm nghĩ, kỷ niệm và các đề xuất cải tiến chương trình cho các khóa sau. | • Hoàn thiện các trang đánh giá và phản hồi trên website. |
| **Thứ 4** | **Kiểm tra Website Hugo & Triển khai** | • Chạy thử nghiệm website Hugo cục bộ bằng lệnh `hugo server -D`.<br>• Kiểm tra hiển thị đa ngôn ngữ (Tiếng Việt và Tiếng Anh), rà soát các liên kết gãy (Broken links) và định dạng bảng biểu.<br>• Build và deploy website lên GitHub Pages / AWS S3 static hosting. | • Website báo cáo thực tập hoạt động trơn tru không lỗi định dạng. |
| **Thứ 5** | **Bảo vệ báo cáo thực tập & Tổng kết** | • Chuẩn bị slide thuyết trình tóm tắt hành trình 12 tuần thực tập.<br>• Diễn tập thuyết trình (Demo sản phẩm pipeline, giải thích thiết kế kiến trúc và trả lời câu hỏi phản biện).<br>• Tham gia buổi bảo vệ báo cáo thực tập chính thức cùng Mentor FCAJ. | • Hoàn thành kỳ thực tập First Cloud AI Journey và bảo vệ thành công báo cáo thực tập. |

---

### Kết quả & Dấu mốc đạt được sau 12 tuần thực tập:

1. **Chuyển mình thành Cloud Data Engineer:** Từ người chưa có kiến thức về Cloud, làm chủ toàn bộ hạ tầng cốt lõi (IAM, VPC, EC2, S3) và hệ sinh thái Big Data của AWS (Glue, Athena, EMR, Redshift, Airflow, Lake Formation).
2. **Kỹ năng giải quyết bài toán thực tế:** Sở hữu tư duy thiết kế hệ thống dữ liệu hiện đại (Modern Data Lakehouse), cân bằng hoàn hảo giữa hiệu năng, độ sẵn sàng cao, bảo mật và tối ưu chi phí.
3. **Bộ tài liệu báo cáo thực tập chuyên nghiệp:** Một trang tài liệu Hugo hoàn chỉnh, đẹp mắt và chi tiết, sẵn sàng làm Portfolio để tự tin ứng tuyển các vị trí Data Engineer / Cloud Engineer tại các doanh nghiệp hàng đầu.
