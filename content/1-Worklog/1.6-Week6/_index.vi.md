---
title: "Worklog Tuần 6"
date: 2026-11-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Tìm hiểu sơ bộ về kiến trúc xử lý dữ liệu thời gian thực (**Streaming Data Ingestion**) với hệ sinh thái **Amazon Kinesis**.
* Phân biệt giữa **Kinesis Data Streams (KDS)** (hàng đợi luồng tùy biến độ trễ thấp) và **Kinesis Data Firehose (KDF)** (nạp dữ liệu Serverless thẳng vào S3/Redshift).
* Họp bàn cùng nhóm làm dự án Workshop: Thống nhất **Proposal GHN Logistics Analytics Platform**, tiếp nhận kiến trúc và nhận bàn giao vai trò **Member 2 (Real-time Serving & State Machine Engineer)**.
* Tham gia sự kiện công nghệ **AWS AI Community Day**: Mở rộng kết nối (Networking) với các bạn sinh viên trường HUFLIT và giao lưu trong cộng đồng AWS Cloud.

---

### Các công việc triển khai trong tuần:

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung công việc & Kế hoạch thực hiện | Sản phẩm / Kết quả đạt được |
| :---: | :--- | :--- | :--- |
| **Thứ 6** | **Họp nhóm & Chốt Proposal Workshop** | • Họp toàn nhóm: Thống nhất đề tài **GHN Logistics Analytics Platform** (Xử lý luồng đơn hàng từ GHN Webhook sang DynamoDB và S3 Iceberg Lakehouse).<br>• Phân tích trách nhiệm 5 domain độc lập: Nhận bàn giao vai trò **Member 2 (Serving & State Machine)** từ Techlead.<br>• Nghiên cứu tài liệu kiến trúc v5.0 và các file hợp đồng giao tiếp (Contracts). | • Biên bản phân công nhóm và tài liệu `docs/TEAM_TIMELINE.md`. |
| **Thứ 7** | **Tìm hiểu sơ lược về Amazon Kinesis** | • **Khái niệm Streaming Data:** Dữ liệu sinh ra liên tục theo thời gian thực (IoT, Clickstream, Logs, đơn hàng).<br>• **Kinesis Data Streams (KDS):** Kiến trúc Shards (1 Shard = 1 MB/s write; 2 MB/s read), chế độ On-demand vs Provisioned.<br>• **Kinesis Data Firehose (KDF):** Dịch vụ nạp dữ liệu Serverless, tự động chuyển đổi định dạng JSON sang Parquet và đẩy vào S3 Data Lake. | • [Amazon Kinesis Documentation](https://docs.aws.amazon.com/kinesis/)<br>• Ghi chép so sánh KDS vs KDF |
| **Thứ 2** | **Bắt tay làm module Member 2: Data Model** | • Định nghĩa cấu trúc Item trong bảng `Orders` trên DynamoDB: Khóa chính `pk=ORDER#{code}`, `sk={created_date}`, cờ trạng thái kết thúc `is_terminal`, và lượt giao hàng `delivery_attempt`.<br>• Cài đặt module `src/lambda/processor/transformer.py`: Phân loại 7 trạng thái kết thúc (Terminal states), chuyển đổi số thực sang `Decimal` tương thích `boto3`. | • Mã nguồn `transformer.py` hoàn thành. |
| **Thứ 3** | **Cài đặt State Machine chống ghi đè** | • Cài đặt logic trong `ddb_writer.py`: Sử dụng `ConditionExpression` hai cấp của DynamoDB để bảo vệ `is_terminal` và so sánh `phase_rank` / `delivery_attempt`.<br>• Cho phép lượt giao lại lần 2 (`delivering attempt 2`) ghi đè hợp lệ lên lần giao thất bại trước đó (`delivery_fail attempt 1`). | • Mã nguồn `ddb_writer.py` với logic Two-Level State Machine. |
| **Thứ 4** | **Tham gia sự kiện AWS AI Community Day** | • Tham dự ngày hội công nghệ **AWS AI Community Day**: Nghe các chuyên gia chia sẻ về xu hướng Generative AI và hiện đại hóa ứng dụng đám mây.<br>• Giao lưu, kết nối networking với các bạn sinh viên ngành CNTT trường Đại học Ngoại ngữ - Tin học TP.HCM (**HUFLIT**).<br>• May mắn tham gia minigame và nhận được phần quà lưu niệm ý nghĩa từ ban tổ chức (bình giữ nhiệt và túi vải canvas AWS). | • Mở rộng mạng lưới quan hệ cộng đồng, quà lưu niệm và bài thu hoạch sự kiện. |
| **Thứ 5** | **Tổng kết tuần & Rà soát tiến độ** | • Đánh giá tiến độ cá nhân: Hoàn thành cấu trúc dữ liệu Member 2 và nắm được kiến thức nền về Streaming.<br>• Chuẩn bị chuyển sang các tuần xử lý dữ liệu lớn chuyên sâu. | • Hoàn thiện ghi chép kỹ thuật Tuần 6. |

---

### Kết quả & Năng lực đạt được sau tuần 6:

1. **Hiểu bản chất Streaming Ingestion:** Nắm được khi nào sử dụng Amazon Kinesis và phân biệt được KDS và KDF trong các bài toán luồng dữ liệu thời gian thực.
2. **Kỹ năng làm việc nhóm hiệu quả:** Phối hợp nhịp nhàng với Techlead và các thành viên khác dựa trên Mock contracts, khởi động module Member 2 đúng tiến độ.
3. **Mở rộng kết nối cộng đồng:** Trải nghiệm sự kiện công nghệ thực tế, học hỏi thêm nhiều góc nhìn mới từ bạn bè trường HUFLIT và cộng đồng AWS.
