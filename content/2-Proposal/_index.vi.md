---
title: "Bản đề xuất"
date: 2026-10-15
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Dự Án: Nền Tảng Dữ Liệu Logistics Cho GHN (GHN Logistics Analytics Platform)

* **Đơn vị thực hiện:** Nhóm HelloWorld (5 thành viên — Contract-Driven Independent Domains)
* **Thành viên phụ trách kỹ thuật (Member 2):** Đinh Hoàng Phương (Data Engineering / Real-time Serving & State Machine)
* **Mã nguồn dự án chung:** [https://github.com/nguyendinhtanloc-Org/aws-workshop/](https://github.com/nguyendinhtanloc-Org/aws-workshop/)
* **Vai trò hệ thống:** Nền tảng dữ liệu phía doanh nghiệp / đối tác tích hợp (Merchant Data Platform), kết nối trực tiếp với dịch vụ vận chuyển Giao Hàng Nhanh (GHN)
* **Trạng thái:** Kiến trúc đã chốt, hoàn thiện bộ kiểm thử và đã triển khai 5 stacks AWS CDK lên AWS Cloud

### Phân công nhóm (5 thành viên)

| Thành viên | Vai trò / Module phụ trách | Phạm vi chính |
|---|---|---|
| **Member 1** *(Nguyễn Tiến Đạt)* | Tech Lead & Webhook Ingestion | Docker local harness, API Gateway + HMAC-SHA256, Webhook Receiver Lambda, SQS FIFO, Reconciliation Job (03:00 AM) |
| **Member 2** *(Đinh Hoàng Phương)* | Real-Time Serving & State Machine | Processor Lambda, 2-Level Hierarchical State Machine (`delivery_attempt`, `phase_rank`, `is_terminal`), DynamoDB Conditional Writes (`< 15 ms`), Bronze Parquet dump |
| **Member 3** *(Nguyễn Đình Tấn Lộc)* | Data Lakehouse & Athena Iceberg | Apache Iceberg v2 DDL (`silver.order_events`, `silver.orders`, `gold.*`), Athena v3 Serverless `MERGE INTO`, Partition Pruning, AWS Step Functions (`OPTIMIZE`/`VACUUM`) |
| **Member 4** *(Nguyễn Vũ Minh)* | Data Governance, Security & Compliance | AWS KMS CMK, IAM Least Privilege Matrix, S3 Lifecycle, PII Masking Views & Redaction tuân thủ Luật 91/2025/QH15 |
| **Member 5** *(Võ Minh Khôi)* | QA, Chaos Testing & BI | Webhook & multi-shop dataset simulator, 6-scenario Chaos Test Suite (`TC-01`..`TC-06`), Amazon QuickSight Dashboard |

---

## 1. Tóm Tắt Điều Hành

Hệ thống được thiết kế để thu thập toàn diện vòng đời dữ liệu vận đơn từ đơn vị vận chuyển Giao Hàng Nhanh (GHN) và phục vụ đồng thời hai luồng nghiệp vụ khác biệt thông qua hai đường dẫn dữ liệu chuyên biệt:

| Tiêu chí | Đường phục vụ vận hành | Đường phục vụ phân tích |
|---|---|---|
| **Nguồn dữ liệu chính** | Webhook (GHN đẩy sự kiện theo thời gian thực) | Webhook + Job đối soát bù giờ hằng ngày lúc 03:00 |
| **Công nghệ lưu trữ** | Amazon DynamoDB (tra cứu đơn lẻ dưới 15ms) | Apache Iceberg trên Amazon S3 (Silver & Gold Tables) |
| **Engine xử lý** | AWS Lambda (Event-driven Processor) | Amazon Athena v3 Serverless (`MERGE INTO` ACID) |
| **Độ trễ dữ liệu** | Dưới 5 giây (Near real-time) | Tối đa 60 phút (Micro-batch) |
| **Đối tượng sử dụng** | Đội ngũ Chăm sóc khách hàng (CSKH), Vận hành kho | Ban điều hành, Đội ngũ Kỹ sư phân tích dữ liệu (BI) |

Ba quyết định kiến trúc cốt lõi:

1. **Webhook-first kết hợp Polling đối soát định kỳ:** Tiếp nhận sự kiện qua Webhook là luồng chính. Việc quét toàn bộ (polling) đơn mở mỗi 5 phút sẽ sinh ra 17 đến 26 triệu lượt gọi API/ngày (tương đương 200 - 300 cuộc gọi/giây) và chắc chắn bị GHN chặn tần suất (rate-limit 429). Do đó, cơ chế Polling chỉ chạy 1 lần/ngày vào lúc 03:00 sáng để bù trừ các gói tin Webhook bị thất lạc do sự cố mạng.
2. **Apache Iceberg trên Amazon S3 kết hợp Athena v3:** Vòng đời mỗi đơn hàng thay đổi trạng thái từ 5 đến 7 lần, đòi hỏi khả năng cập nhật bản ghi từng dòng (Row-level Upsert). Việc sử dụng tính năng `MERGE INTO` của Athena v3 Serverless giúp tối ưu chi phí dưới $2/tháng, loại bỏ nhu cầu duy trì cụm Glue Spark chạy nền tốn kém ($30 - $60/tháng).
3. **Máy trạng thái miễn nhiễm ghi đè nghịch đảo (Out-of-Order Immunity):** Đơn hàng khi đã chạm mốc trạng thái kết thúc (`delivered`, `returned`, `cancelled`) sẽ được bảo vệ tuyệt đối, từ chối mọi sự kiện cập nhật cũ gửi đến muộn, ngăn ngừa lỗi ghi đè dữ liệu sai lệch.

Tổng chi phí vận hành ước tính: **~$40/tháng**, nằm trọn vẹn trong ngân sách $200 AWS Credit cấp cho kỳ thực tập.

---

## 2. Bối Cảnh Và Vấn Đề Cần Giải Quyết

GHN đóng vai trò là đối tác vận chuyển chiến lược của doanh nghiệp thương mại điện tử. Dữ liệu vận đơn vừa là chứng từ hợp đồng dịch vụ giao nhận, vừa là căn cứ hạch toán thuế, đồng thời chứa thông tin định danh cá nhân (PII) cần được bảo vệ nghiêm ngặt theo **Nghị định 13/2023/NĐ-CP** và **Luật Bảo vệ dữ liệu cá nhân (Luật 91/2025/QH15)**.

Ba đặc điểm kỹ thuật mang tính thách thức quyết định thiết kế hệ thống:

* **Quy mô xử lý lớn:** Hệ thống tiếp nhận trung bình 30.000 đơn hàng mới mỗi ngày; duy trì liên tục từ 60.000 đến 90.000 đơn hàng đang mở (chưa giao xong) tại mọi thời điểm.
* **Biến động trạng thái liên tục (Mutable State):** Mỗi đơn hàng chuyển đổi trạng thái trung bình 5 đến 7 lần (`ready_to_pick` -> `picking` -> `storing` -> `delivering` -> `delivered`). Dữ liệu mang bản chất đột biến cao (mutable), không phải dạng chỉ ghi thêm (append-only) thuần túy.
* **Giao diện API hạn chế truy vấn danh sách:** Hệ thống GHN không hỗ trợ API liệt kê danh sách đơn hàng đang mở (`list-orders`); lập trình viên bắt buộc phải có mã đơn hàng cụ thể (`order_code`) mới có thể truy vấn chi tiết. Do đó, danh sách mã đơn đang hoạt động phải được quản lý như một **trạng thái nội bộ của pipeline** thay vì cấu hình tĩnh.

---

## 3. Mục Tiêu Và Phạm Vi Dự Án

### Mục tiêu kỹ thuật
* Thu thập 100% sự kiện trạng thái vận đơn, bảo toàn dữ liệu kể cả khi kết nối mạng giữa GHN và AWS gặp sự cố.
* Tra cứu trạng thái đơn hàng điểm lẻ với độ trễ phản hồi dưới 15 ms phục vụ ứng dụng cổng thông tin vận hành và CSKH.
* Cung cấp báo cáo chỉ số hiệu suất giao vận (KPIs) với tần suất làm mới dữ liệu không quá 60 phút.
* Đảm bảo tuân thủ Luật 91/2025/QH15: người dùng tầng BI hoàn toàn không nhìn thấy dữ liệu PII thô của khách hàng.

### Ngoài phạm vi dự án
* Không quản lý danh mục sản phẩm, kho hàng vật lý, và đối soát công nợ tiền mặt trực tiếp.
* Không thay thế hệ thống Quản lý Đơn hàng (OMS) lõi của doanh nghiệp.

---

## 4. Kiến Trúc Giải Pháp Đề Xuất

![Sơ đồ kiến trúc tổng thể GHN Logistics Analytics Platform](/images/2-Proposal/architechture_proposal.png)

```mermaid
graph TD
  WH[GHN Webhook] --> APIGW[Amazon API Gateway]
  APIGW --> RECEIVER[Webhook Receiver Lambda]
  RECEIVER --> RAW[Amazon S3 Raw]
  RECEIVER --> FIFO[Amazon SQS FIFO]
  CRON[EventBridge Cron 03:00] --> RECON[Reconciliation Lambda]
  RECON --> FIFO
  FIFO --> PROC[Processor Lambda]
  PROC --> DDB[Amazon DynamoDB Orders]
  PROC --> DLQ[Amazon SQS DLQ]
  PROC --> BRONZE[Amazon S3 Bronze Parquet]
  BRONZE --> MERGE[Amazon Athena v3]
  MERGE --> EVENTS[Iceberg silver.order_events]
  MERGE --> ORDERS[Iceberg silver.orders]
  EVENTS --> GOLD[Iceberg gold.delivery_kpis]
  ORDERS --> QS[Amazon QuickSight]
  GOLD --> QS
```

### 4.1. Phân tầng dữ liệu và Nguồn sự thật (Single Source of Truth)

| Tầng | Vị trí lưu trữ vật lý | Đóng vai trò Nguồn sự thật cho | Thời gian lưu trữ (TTL) |
|---|---|---|---|
| **Raw Layer** | S3 `s3://ghn-lakehouse-raw/` | Bản sao nguyên vẹn của mọi payload JSON từ GHN | 30 ngày (Lifecycle) |
| **Bronze Layer** | S3 `s3://ghn-lakehouse-bronze/` | Dữ liệu trung gian chuẩn hóa định dạng Parquet | 90 ngày |
| **Silver Orders** | Apache Iceberg `silver.orders` | Trạng thái hiện hành mới nhất của từng đơn hàng | Lưu trữ vĩnh viễn |
| **Silver Events** | Apache Iceberg `silver.order_events` | Toàn bộ chuỗi lịch sử chuyển đổi trạng thái đơn | Lưu trữ vĩnh viễn |
| **Gold Layer** | Apache Iceberg `gold.delivery_kpis` | Bảng tổng hợp các chỉ số KPI theo ngày và tuyến | Lưu trữ vĩnh viễn |
| **Serving Layer** | Amazon DynamoDB `Orders` table | Tra cứu đơn điểm lẻ phục vụ CSKH và Webhook deduplication | Vĩnh viễn (hoặc theo vòng đời vận đơn) |
| **Dead-Letter Queue** | Amazon SQS DLQ | Ghi vết các bản tin lỗi để phân tích và replay | 14 ngày |

### 4.2. Tầm quan trọng của Tầng Raw
Bộ thu nạp Webhook ghi nhận dữ liệu vào Amazon S3 Raw **trước** khi gửi tin nhắn vào SQS FIFO. Trong tình huống hệ thống xử lý phía sau quá tải, lỗi cấu hình schema hoặc Lambda bị ngắt, toàn bộ dữ liệu gốc vẫn an toàn trên S3, sẵn sàng cho quy trình Replay mà không bị mất mát bất kỳ sự kiện nào.

---

## 5. Thiết Kế Chi Tiết Các Thành Phần Kỹ Thuật

### 5.1. Máy trạng thái phân cấp chống lỗi tin nhắn đến muộn (Out-of-Order State Machine)

Hệ thống phân loại toàn bộ trạng thái đơn hàng của GHN thành 4 cấp độ thứ bậc logic:

* **Cấp 1 - Giai đoạn Lấy hàng:** `ready_to_pick` -> `picking` -> `picked`
* **Cấp 2 - Giai đoạn Vận chuyển kho:** `storing` -> `sorting` -> `transporting`
* **Cấp 3 - Vòng lặp Giao hàng & Thử lại:** `delivering` -> `delivery_fail` -> (chờ giao lại) -> `delivering`
* **Cấp 4 - Trạng thái Kết thúc (Terminal States):** `delivered`, `returned`, `cancelled`, `lost`, `damage`, `scrap`, `exception`

Quy tắc ưu tiên so sánh bản ghi khi có tranh chấp dữ liệu:

```
is_terminal > delivery_attempt > phase_rank > updated_at
```

1. **Trạng thái kết thúc là bất biến:** Khi đơn hàng đã đạt trạng thái kết thúc (ví dụ: `delivered`), hệ thống kích hoạt cờ `is_terminal = true`. Mọi gói tin đến muộn thuộc giai đoạn giao hàng trước đó đều bị từ chối cập nhật.
2. **Bộ đếm lượt giao hàng (Delivery Attempt Counter):** `delivery_attempt = 1 + số lần xuất hiện delivery_fail trước đó`. Lượt giao thứ hai (`attempt = 2`) luôn có quyền ưu tiên ghi đè lên lượt giao thứ nhất (`attempt = 1`).
3. **Thứ tự nội bộ lượt giao (Phase Rank):** Trong cùng một lượt giao, trạng thái `delivering` (rank 40) không được phép ghi đè lên `delivery_fail` (rank 50) kể cả khi có sai lệch đồng hồ hệ thống.

Cơ chế này được hiện thực hóa đồng bộ trên cả **Amazon DynamoDB** (bằng `ConditionExpression`) và **Apache Iceberg** (thông qua câu lệnh SQL `MERGE INTO` kết hợp hàm phân tích `ROW_NUMBER()`).

### 5.2. Đảm bảo tính lũy thừa (Idempotency) trên từng mắt xích

* **Từ Webhook vào SQS FIFO:** Sinh khóa `MessageDeduplicationId = sha256(order_code || status || updated_at || weight || cod)` giúp SQS loại bỏ tức thì các bản tin trùng lặp trong cửa sổ 5 phút.
* **Từ Lambda Processor vào DynamoDB:** Sử dụng khóa chính phân vùng `pk = ORDER#{order_code}` kết hợp biểu thức điều kiện ghi `attribute_not_exists(pk)` để loại bỏ việc ghi đè vô nghĩa khi nhận bản tin lặp.
* **Từ Bronze vào Silver Iceberg:** Tạo khóa sự kiện duy nhất `event_id = sha256(order_code || status || updated_at)` và chỉ chèn khi `WHEN NOT MATCHED`, đảm bảo số dòng không bao giờ bị tăng đột biến khi chạy lại job.

---

## 6. Định Nghĩa Bộ Chỉ Số Hiệu Suất Giao Vận (Logistics KPIs)

Hệ thống tự động tổng hợp 4 chỉ số đo lường hiệu quả cốt lõi phục vụ kinh doanh:

1. **First-Attempt Delivery Rate (FADR - Tỷ lệ giao thành công lần đầu):**  
   Đo lường năng lực giao hàng ngay trong lần phát đầu tiên của shipper:
   `FADR = (Số đơn delivered với attempt = 1) / (Tổng số đơn hoàn tất lượt giao 1)`
2. **Return Rate (Tỷ lệ hoàn hàng):**  
   Xác định tỷ lệ hàng bị trả về kho theo nhóm đoàn hệ (cohort 7 - 10 ngày):
   `Return Rate = (Số đơn returned) / (Tổng số đơn đã kết thúc)`
3. **On-Time Delivery Rate (OTDR - Tỷ lệ giao hàng đúng hẹn):**  
   Đo lường mức độ đáp ứng cam kết SLA thời gian giao:
   `OTDR = (Số đơn delivered có delivered_at <= sla_committed_at) / (Tổng số đơn delivered)`
4. **Pick-to-Delivery Lead Time (Thời gian giao hàng toàn trình):**  
   Thời gian trung bình tính từ lúc lấy hàng thành công tại kho người gửi đến khi giao tận tay người nhận:
   `Lead Time = AVG(delivered_at - picked_at)`

---

## 7. Bảo Mật Và Tuân Thủ (Luật 91/2025/QH15 & Nghị Định 13/2023/NĐ-CP)

* **Mã hóa dữ liệu lưu trữ (Encryption at Rest):** Toàn bộ dữ liệu trên S3, DynamoDB và SQS đều được mã hóa bằng khóa quản lý bởi khách hàng (AWS KMS Customer Managed Keys - CMK) với cơ chế tự động xoay khóa định kỳ hằng năm.
* **Mặt nạ dữ liệu động cho tầng BI (Dynamic Data Masking):** Tạo View truy vấn bảo mật `ghn_analytics.orders_masked` trên Athena để ẩn các trường dữ liệu nhạy cảm:
  * Số điện thoại khách hàng (`to_phone`): che mờ chỉ giữ 3 số đầu và 2 số cuối (ví dụ: `090*****89`).
  * Tên khách hàng (`to_name`): thu gọn thành ký tự đầu (ví dụ: `N***`).
* **Thực thi Quyền được lãng quên (Right to be Forgotten):** Khi nhận được yêu cầu xóa hợp lệ từ chủ thể dữ liệu, hệ thống cập nhật giá trị các trường PII thành `'REDACTED'` trên cả DynamoDB và bảng `silver.orders`. Tầng S3 Raw tự động làm sạch sau 30 ngày theo vòng đời lưu trữ.

---

## 8. Kế Hoạch Kiểm Thử Toàn Diện (Testing & QA)

Dự án thiết lập bộ kiểm thử tự động gồm **69 kịch bản kiểm thử (test cases)** thực thi độc lập không phụ thuộc mạng (`python run_tests.py`), bao phủ 100% các logic nghiệp vụ quan trọng.

Hệ thống được kiểm định độ bền thông qua 6 kịch bản Chaos Test trên môi trường mô phỏng LocalStack và Docker Trino Iceberg:
* **TC-01:** Bảo toàn thứ tự tuần tự của chuỗi sự kiện Webhook trên SQS FIFO.
* **TC-02:** Xử lý chính xác kịch bản giao lại lần 2 (`delivering(1)` -> `delivery_fail` -> `delivering(2)` -> `delivered`).
* **TC-03:** Kháng sự kiện đến muộn (`delivered` ghi nhận lúc 11:00 không bị gói tin `delivering(1)` gửi đến lúc 11:05 ghi đè).
* **TC-04:** Tính lũy thừa của bảng nhật ký `order_events` khi replay cùng một tệp dữ liệu.
* **TC-05:** Tự động bung tách mảng `log` lịch sử thành từng dòng sự kiện riêng biệt.
* **TC-06:** Khả năng tương thích hoàn toàn của cú pháp `MERGE INTO` giữa môi trường kiểm thử Trino và môi trường AWS Athena v3.

---

## 9. Dự Toán Chi Phí Chi Tiết (Cost & FinOps Estimation)

Ước tính chi phí vận hành hằng tháng trên nền tảng AWS cho quy mô 30.000 đơn/ngày:

| Dịch vụ AWS | Cấu hình & Tải tính toán dự kiến | Chi phí ước tính / tháng |
|---|---|---|
| **Amazon API Gateway + AWS Lambda** | Receiver (~100.000 req/tháng) + Processor + Reconciliation | ~$1.20 |
| **Amazon SQS FIFO** | Hàng đợi đệm bảo đảm thứ tự tuần tự tuyệt đối | ~$0.40 |
| **Amazon S3** | 10 GB Raw (kèm lifecycle) + 20 GB Silver/Gold Iceberg | ~$1.20 |
| **Amazon DynamoDB** | Chế độ On-demand (~1 triệu lượt ghi + 2 triệu lượt đọc) | ~$2.50 |
| **Amazon Athena v3 Serverless** | `MERGE INTO` chạy 24 lần/ngày x ~50 MB quét + phân tích BI | ~$1.50 |
| **Amazon QuickSight** | 1 Author License + Reader sessions phân tích | ~$29.00 |
| **AWS KMS, CloudWatch, Secrets Manager** | Quản lý khóa KMS, Log retention 14 ngày, Budget alerts | ~$4.50 |
| **Tổng cộng** | **Hệ thống Lakehouse hoàn chỉnh, End-to-End, có Dashboard BI** | **~$40.30 / tháng** |

Ngân sách nằm hoàn toàn trong giới hạn **$200 AWS Credit** được tài trợ cho 3 tháng thử nghiệm của chương trình thực tập.

---

## 10. Quản Trị Rủi Ro Và Giải Pháp Giảm Thiểu

| Rủi ro kỹ thuật | Mức độ | Hậu quả tiềm ẩn | Giải pháp khắc phục đề xuất |
|---|---|---|---|
| Gián đoạn kết nối Webhook giữa GHN và AWS | Trung bình | Sự kiện cập nhật không tới, đơn bị đứng trạng thái | Job đối soát chạy 03:00 hằng ngày tự động rà soát và bù đắp sự kiện; mảng `log` bảo toàn đầy đủ các bước trung gian |
| Xung đột ghi đồng thời trên Iceberg (OCC Conflict) | Thấp | Xung đột commit giữa tác vụ nén tệp và tác vụ merge | Sử dụng AWS Step Functions điều phối tuần tự; tách tác vụ `OPTIMIZE` / `VACUUM` sang khung giờ 02:00 sáng |
| GHN bổ sung mã trạng thái nghiệp vụ mới | Trung bình | Hệ thống không nhận diện được trạng thái | Áp dụng chính sách `unknown_state`: tự động gán nhãn an toàn và đưa vào bảng cảnh báo ngoại lệ, không làm gián đoạn pipeline |
| Phát sinh chi phí đột biến do truy vấn quét dữ liệu lớn | Thấp | Vượt định mức ngân sách tài trợ | Cấu hình AWS Budget Alert cảnh báo ở ngưỡng 80%; thiết lập tham số `bytes_scanned_cutoff_per_query = 10 GB` trên Athena |

---

## 11. Kế Hoạch Triển Khai Chi Tiết (Implementation Roadmap)

* **Tuần 1 - Môi trường mô phỏng cục bộ & Luồng phục vụ nhanh:**  
  Dựng Docker Compose (Trino, Iceberg REST, MinIO, LocalStack). Kiểm thử máy trạng thái phân cấp trong bộ điều phối `OrderWriter`. Thiết lập API Gateway Webhook Receiver kết nối SQS FIFO.
* **Tuần 2 - Tầng Lakehouse Iceberg & Athena Serverless:**  
  Khai báo cấu trúc bảng Iceberg `orders` và `order_events` trên AWS Glue Data Catalog bằng AWS CDK. Tối ưu câu lệnh `MERGE INTO` đảm bảo tính lũy thừa.
* **Tuần 3 - Quản trị an toàn dữ liệu & Kiểm thử Chaos:**  
  Thiết lập mã hóa AWS KMS CMK, tạo Masking View che mờ dữ liệu PII và hoàn thiện quy trình Redaction. Chạy nghiệm thu toàn bộ 6 kịch bản Chaos Test (TC-01 đến TC-06).
* **Tuần 4 - Đóng gói Staging trên AWS & Xây dựng Dashboard BI:**  
  Triển khai toàn bộ hạ tầng bằng AWS CDK lên môi trường AWS Cloud. Kết nối Amazon QuickSight và trực quan hóa 4 chỉ số KPI vận hành giao nhận. Hoàn thiện tài liệu vận hành và chuyển giao runbook.
