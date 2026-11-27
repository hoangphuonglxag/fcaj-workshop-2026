---
title: "AWS Glue vs AWS Lambda - Chọn Cái Nào Cho Công Việc ETL Của Bạn?"
date: 2026-10-28
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---


* **Tác giả:** Nhóm HelloWorld
* **Ngày đăng bài:** 28/10/2026
* **Diễn đàn công bố:** [Cộng đồng AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2319155848849374/)

---

## 1. Đặt Vấn Đề

Khi xây dựng các đường ống dữ liệu không máy chủ (Serverless Data Pipelines) trên AWS, hai dịch vụ tính toán được nhắc đến nhiều nhất cho các tác vụ chuyển đổi dữ liệu là **AWS Lambda** và **AWS Glue**.

Cả hai đều có chung đặc điểm cốt lõi của mô hình Serverless: không cần quản trị máy chủ, tự động co giãn và chỉ tính tiền khi mã nguồn thực thi. Tuy nhiên, việc áp dụng sai công cụ cho bài toán thực tế có thể dẫn đến thất bại hệ thống do vượt ngưỡng giới hạn kỹ thuật (Quota Limits) hoặc làm gia tăng chi phí vận hành không cần thiết.

Bài viết này phân tích sự khác biệt về mặt kiến trúc giữa AWS Glue và AWS Lambda, qua đó cung cấp ma trận quyết định giúp kỹ sư dữ liệu đưa ra lựa chọn chuẩn xác.

---

## 2. So Sánh Chi Tiết Các Tiêu Chí Kỹ Thuật

| Tiêu chí kỹ thuật | AWS Lambda | AWS Glue (ETL Job) |
| :--- | :--- | :--- |
| **Mô hình tính toán** | Đơn luồng / Container thực thi vi mô | Tính toán phân tán đa nút dựa trên Apache Spark |
| **Thời gian chạy tối đa (Timeout)** | **15 phút** (Cố định, không thể tăng thêm) | Lên tới **48 giờ** hoặc không giới hạn |
| **Dung lượng bộ nhớ (RAM)** | 128 MB đến 10 GB | Tự động phân bổ theo DPU (1 DPU = 16 GB RAM + 4 vCPUs) |
| **Bộ nhớ tạm thời (Scratch Disk)** | 512 MB đến 10 GB (`/tmp`) | Không giới hạn nhờ liên kết ổ đĩa mạng phân tán |
| **Độ trễ khởi động (Cold Start)** | Rất thấp (vài trăm mili-giây) | Mất từ 10 giây đến vài phút để khởi động cụm Spark |
| **Kích thước dữ liệu phù hợp** | Dưới 100 MB / tệp (Micro-batch, Single record) | Từ vài Gigabyte đến hàng trăm Terabyte (Big Data) |
| **Mô hình tính phí** | Số lượng invocations + thời gian chạy (mili-giây) | Số lượng DPU tiêu thụ theo thời gian chạy (tính theo giây) |

---

## 3. Phân Tích Chuyên Sâu Từng Trường Hợp Sử Dụng

### Khi nào nên chọn AWS Lambda?
AWS Lambda phát huy hiệu quả tối đa trong các kiến trúc **hướng sự kiện (Event-driven Architecture)** có đặc tính tức thời:
* **Xử lý tệp tin đơn lẻ, kích thước nhỏ:** Khi có một tệp CSV hoặc JSON dung lượng vài Megabyte vừa được tải lên S3 (`s3:ObjectCreated:*`), Lambda có thể lập tức kích hoạt để kiểm tra tính hợp lệ (Validation), bóc tách trường thông tin và ghi vào Amazon DynamoDB hoặc Amazon RDS.
* **Xử lý luồng sự kiện thời gian thực (Real-time Stream Processing):** Đóng vai trò là consumer tiêu thụ các lô bản ghi nhỏ từ Amazon Kinesis Data Streams hoặc Amazon SQS.
* **Yêu cầu độ trễ phản hồi cực thấp:** Cần hoàn thành tác vụ trong vòng vài giây mà không phải chờ đợi thời gian khởi tạo cụm máy tính toán.

### Khi nào nên chọn AWS Glue?
AWS Glue là lựa chọn bắt buộc cho các bài toán **xử lý dữ liệu lớn hàng loạt (Heavy Batch ETL)**:
* **Khối lượng dữ liệu vượt ngưỡng bộ nhớ:** Khi kích thước tệp đầu vào lên tới hàng chục Gigabyte, việc nạp toàn bộ vào RAM của một hàm Lambda sẽ gây lỗi tràn bộ nhớ (Out-of-Memory). Cụm Spark phân tán của Glue sẽ chia nhỏ dữ liệu thành các partition và xử lý song song trên nhiều worker.
* **Các phép biến đổi phức tạp:** Nhu cầu kết hợp (JOIN) nhiều bảng dữ liệu lịch sử lớn, thực hiện các phép gom nhóm (Aggregation) phức tạp hoặc chuẩn hóa cấu trúc dữ liệu khổng lồ.
* **Tối ưu hóa định dạng lưu trữ Data Lake:** Chuyển đổi toàn bộ dữ liệu thô sang các định dạng tệp dạng cột nén như **Apache Parquet**, **ORC** hoặc tích hợp các định dạng bảng hiện đại như **Apache Iceberg**.
* **Thời gian thực thi kéo dài:** Các tác vụ phân tích chuyên sâu cần thời gian chạy vượt quá ngưỡng 15 phút của Lambda.

---

## 4. Ma Trận Quyết Định Kiến Trúc (Architecture Decision Matrix)

Để đưa ra quyết định nhanh chóng, kỹ sư dữ liệu có thể áp dụng lưu đồ sau:

1. *Dữ liệu đầu vào là sự kiện đơn lẻ hay tệp nhỏ (< 100 MB) và cần xử lý ngay lập tức?*  
   $\rightarrow$ **Chọn AWS Lambda**.
2. *Dữ liệu có dung lượng từ hàng Gigabyte trở lên hoặc cần JOIN nhiều tập dữ liệu lớn?*  
   $\rightarrow$ **Chọn AWS Glue**.
3. *Tác vụ tính toán có nguy cơ chạy vượt quá 15 phút?*  
   $\rightarrow$ **Chọn AWS Glue**.
4. *Bài toán tối ưu chi phí:*  
   * Với khối lượng tệp nhỏ chạy ngắt quãng: Lambda tiết kiệm chi phí hơn vì thời gian chạy ngắn (mili-giây).
   * Với khối lượng dữ liệu lớn cần Spark: Glue tối ưu chi phí hơn vì tận dụng tính toán song song, tránh việc phải chia nhỏ tệp thủ công để gọi hàng ngàn Lambda functions.

---

## 5. Mô Hình Kiến Trúc Kết Hợp

Trong thực tế doanh nghiệp, hai dịch vụ này thường được phối hợp nhịp nhàng theo mô hình phân tầng:
* **Tầng thu nạp (Ingestion):** AWS Lambda đóng vai trò bộ lọc tiền xử lý nhanh các tệp tải lên S3 Raw.
* **Tầng làm giàu dữ liệu (Batch Enrichment):** AWS Glue định kỳ chạy theo lịch (hoặc qua EventBridge/Step Functions) để tổng hợp toàn bộ dữ liệu từ S3 Raw sang S3 Gold phục vụ khai phá dữ liệu chuyên sâu.

---

## 6. Lời Kết

Không có dịch vụ nào tốt hơn một cách tuyệt đối, chỉ có dịch vụ phù hợp nhất với đặc thù khối lượng công việc (Workload). Nắm vững ranh giới kỹ thuật giữa Lambda và Glue giúp kỹ sư xây dựng hệ thống dữ liệu đám mây vừa đảm bảo hiệu năng cao, vừa kiểm soát chi phí tối ưu.
