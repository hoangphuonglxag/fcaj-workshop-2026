---
title: "AWS Glue Bookmarks - Cách Xử Lý Data Tăng Dần Mà Không Tốn Thêm Chi Phí"
date: 2026-11-03
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---


* **Tác giả:** Nhóm HelloWorld
* **Ngày đăng bài:** 03/11/2026
* **Diễn đàn công bố:** [Cộng đồng AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2325017111596581/)

---

## 1. Vấn Đề Thực Tế Trong Các Tác Vụ ETL Định Kỳ

Trong quá trình vận hành một hồ dữ liệu (Data Lake) trên Amazon S3, dữ liệu mới liên tục được đẩy vào theo thời gian thực hoặc theo từng đợt định kỳ hàng giờ/hàng ngày. 

Một bài toán kinh điển mà kỹ sư dữ liệu luôn phải đối mặt khi lập lịch chạy một Glue ETL Job hàng đêm là:
* **Làm sao để Job chỉ đọc những tệp tin mới được thêm vào kể từ lần chạy trước?**
* Nếu không có cơ chế ghi nhớ, Job sẽ phải quét lại (Full Scan) toàn bộ dữ liệu từ trước đến nay.

### Hậu quả nếu không xử lý nạp gia tăng (Incremental Loading):
1. **Lãng phí chi phí DPU khổng lồ:** Dung lượng dữ liệu lịch sử tích lũy càng lớn thì thời gian chạy job càng kéo dài, kéo theo chi phí tính toán DPU tăng phi mã theo cấp số cộng.
2. **Nguy cơ trùng lặp dữ liệu (Data Duplication):** Nếu tầng lưu trữ hạ nguồn không có cơ chế `UPSERT` hay `MERGE`, việc quét lại toàn bộ dữ liệu cũ sẽ sinh ra các bản ghi trùng lặp, làm sai lệch toàn bộ báo cáo phân tích kinh doanh.
3. **Phức tạp hóa logic ứng dụng:** Kỹ sư thường phải tự viết thêm bảng theo dõi trạng thái (State Table) trên DynamoDB hoặc lọc thủ công theo tiền tố ngày tháng (Prefix filtering), gây tốn kém thời gian bảo trì.

Để giải quyết vấn đề này một cách tự động và hoàn toàn miễn phí, AWS Glue cung cấp tính năng **Job Bookmarks**.

---

## 2. Cơ Chế Hoạt Động Của AWS Glue Job Bookmarks

**AWS Glue Job Bookmarks** là cơ chế tích hợp sẵn giúp theo dõi trạng thái dữ liệu đã xử lý giữa các lần chạy liên tiếp của một tác vụ ETL.

### Nguyên lý hoạt động:
* **Với nguồn dữ liệu Amazon S3:** Khi Job Bookmarks được kích hoạt, Glue ghi nhận siêu dữ liệu của các đối tượng đã được đọc trong lần chạy trước (bao gồm thời gian chỉnh sửa cuối `LastModifiedTime`, phiên bản tệp và các khóa phân vùng thư mục). Ở lần chạy kế tiếp, Glue tự động bỏ qua toàn bộ các tệp tin cũ và chỉ phân phối các tệp tin mới phát sinh vào cụm tính toán Apache Spark.
* **Với nguồn cơ sở dữ liệu quan hệ (JDBC Source):** Job Bookmarks theo dõi cột khóa chính tăng dần (Primary Key) hoặc cột dấu thời gian cập nhật (`updated_at`) để xác định mốc dữ liệu mới cần trích xuất.

---

## 3. Ba Trạng Thái Cấu Hình Của Job Bookmarks

Khi cấu hình một Glue Job, kỹ sư có thể lựa chọn 1 trong 3 trạng thái của Bookmark:

1. **Enable (Kích hoạt - Khuyên dùng cho môi trường Production):**
   * Job tự động duy trì và cập nhật trạng thái sau mỗi lần chạy thành công.
   * Đảm bảo chỉ xử lý dữ liệu gia tăng, triệt tiêu nguy cơ trùng lặp bản ghi.
2. **Disable (Vô hiệu hóa):**
   * Job bỏ qua toàn bộ lịch sử và luôn thực hiện quét toàn bộ dữ liệu nguồn (Full Scan).
   * Phù hợp khi cần chạy lại toàn bộ dữ liệu từ đầu để tái cấu trúc Data Lake.
3. **Pause (Tạm dừng mốc kiểm tra):**
   * Giữ nguyên mốc trạng thái của lần chạy thành công gần nhất.
   * Dù Job có chạy lại bao nhiêu lần, nó vẫn chỉ đọc các tệp tin phát sinh từ mốc bị tạm dừng đó. Rất hữu ích trong quá trình kiểm thử hoặc khắc phục sự cố mà không làm mất điểm đánh dấu của hệ thống.

---

## 4. Lợi Ích Vận Hành & Tối Ưu Chi Phí

* **Cắt giảm thời gian thực thi (Job Duration):** Thay vì mất hàng giờ để đọc lại hàng trăm Gigabyte dữ liệu cũ, Glue Job chỉ mất vài phút để xử lý các tệp mới phát sinh trong ngày.
* **Tiết kiệm tối đa chi phí DPU:** Chi phí tính toán của Glue phụ thuộc trực tiếp vào thời gian chạy. Rút ngắn thời gian job giúp doanh nghiệp tiết kiệm từ 70% đến 90% chi phí vận hành ETL.
* **Không tốn phí kích hoạt:** Bản thân tính năng Job Bookmarks được AWS cung cấp **hoàn toàn miễn phí** và không phát sinh bất kỳ chi phí duy trì trạng thái nào.

---

## 5. Các Lưu Ý Kỹ Thuật Quan Trọng Khi Sử Dụng

Mặc dù Job Bookmarks rất mạnh mẽ, kỹ sư dữ liệu cần lưu ý các quy tắc sau để tránh lỗi phát sinh:
1. **Quy tắc ghi đè tệp:** Job Bookmarks theo dõi các tệp tin mới được thêm vào. Nếu một tệp cũ bị ghi đè nội dung nhưng giữ nguyên kích thước và tên tệp trong một khoảng thời gian ngắn, Bookmark có thể bỏ sót việc cập nhật. Vì vậy, kiến trúc Data Lake nên tuân thủ nguyên tắc **Bất biến (Immutable Data)** – luôn ghi tệp mới với tên hoặc dấu thời gian riêng biệt.
2. **Kỹ thuật chạy bù dữ liệu (Backfilling & Rewind):** Khi logic biến đổi dữ liệu trong code bị thay đổi và bạn muốn chạy lại dữ liệu cho một khoảng thời gian trong quá khứ, bạn có thể thực hiện thao tác **Reset Job Bookmark** qua AWS Console hoặc AWS CLI:
   ```bash
   aws glue reset-job-bookmark --job-name my-daily-etl-job
   ```
3. **Định dạng tệp hỗ trợ:** Job Bookmarks hoạt động tối ưu nhất với các định dạng tệp chuẩn trên S3 như JSON, CSV, Apache Parquet, Apache ORC và Avro.

---

## 6. Lời Kết

AWS Glue Job Bookmarks là một tính năng tuy nhỏ nhưng mang lại giá trị kinh tế và kỹ thuật to lớn cho bất kỳ kiến trúc dữ liệu nào trên AWS. Việc hiểu rõ nguyên lý và áp dụng chuẩn xác tính năng này sẽ giúp hệ thống Data Lake của bạn vận hành trơn tru, chống trùng lặp dữ liệu và tiết kiệm ngân sách đám mây hiệu quả.
