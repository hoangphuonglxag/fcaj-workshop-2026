---
title: "Kiểm Thử Tự Động & Chaos Testing"
menuTitle: "Testing & Chaos Suite"
date: 2024-10-01
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

## 1. Kiểm Thử Unit Tests & Lint (Không Cần Mạng / Docker)

```bash
ruff check src cdk tests scripts
pytest -m "not integration and not e2e"
python3 run_tests.py
```

Kết quả đạt **69/69 unit test cases PASSED 100%**, bao phủ: chuẩn hóa trạng thái, tính `delivery_attempt` từ mảng `log`, bảo vệ terminal state, chống out-of-order stale, clock skew, retry loop, projection Bronze → Staging và CDK template assertions.

---

## 2. Kiểm Thử Lakehouse & Bộ 6 Kịch Bản Chaos Test (`TC-01` → `TC-06`)

Chạy trên môi trường Docker Harness (**Trino 435 + MinIO + Iceberg REST + LocalStack**):

```bash
# Kiểm thử riêng module Lakehouse & CDK AnalyticsStack
pytest tests/test_lakehouse_projection.py tests/test_analytics_stack.py -v

# Nạp bộ dữ liệu mẫu đa trạng thái & kiểm chứng toàn vẹn Staging -> Silver -> Gold
python3 scripts/demo_lakehouse_dataset.py --date 2026-11-30 --count 12
python3 scripts/validate_lakehouse.py --order-code <MA_DON> --date 2026-11-30

# Chạy toàn bộ 6 kịch bản Chaos Test & Đối soát MD5 xuyên suốt 3 lớp
python3 scripts/run_chaos_suite.py
python3 scripts/reconcile_pipeline.py
```

| Mã | Kịch bản Chaos Test | Kết quả kỳ vọng |
|----|---------------------|-----------------|
| **TC-01** | Webhook FIFO sequencing | 3 event liên tiếp của cùng 1 đơn xử lý đúng thứ tự tuyệt đối |
| **TC-02** | Vòng lặp giao lại lần 2 | `delivering(1)` → `delivery_fail(1)` → `delivering(2)` → `delivered` → bảng `orders` lưu `delivered (attempt 2)` |
| **TC-03** | Chống out-of-order stale | `delivered` lúc 11:00 rồi `delivering(1)` lúc 11:05 → `delivered` bất biến |
| **TC-04** | Idempotent event log | Chạy lại cùng batch → số dòng `order_events` không tăng |
| **TC-05** | Bung mảng `log` lịch sử | Payload có 5 bước trong `log` → bung đủ 5 dòng vào `order_events` |
| **TC-06** | Athena/Trino SQL parity & Compaction | `MERGE INTO` và `OPTIMIZE` chạy thành công 100% cú pháp trên Trino |

---

## 3. Video Demo Thực Tế & Minh Chứng Giám Sát Trên AWS

Dưới đây là video quay thực tế toàn bộ pipeline trên AWS kèm ảnh chụp trực tiếp từ môi trường `ap-southeast-1`:

- **Video Demo End-to-End:** [Xem Video Demo Pipeline trên AWS (Google Drive)](https://drive.google.com/file/d/1dhVB-bGcnkiNKpHfWtj2x_kJcyd5wAnU/view?usp=sharing)
- **Tầng Phục Vụ Thực Thời (DynamoDB `Orders` `<15ms` — `pk=ORDER#LYPB9X` khớp 100% với bảng Athena Silver):**
  ![Amazon DynamoDB Orders Table](/images/5-Workshop/aws-console-dynamodb.png)
- **Hàng Đợi Đệm & Cách Ly Lỗi (Amazon SQS FIFO & DLQ — `0` tin nhắn lỗi trong DLQ):**
  ![Amazon SQS FIFO & DLQ](/images/5-Workshop/aws-console-ingestion.png)
- **Giám Sát & Cảnh Báo (12/12 CloudWatch Alarms `OK` + Dashboard `GHN-Pipeline-Ops`: `6.68K` webhook invocations, `6.66K` processor runs, `0` errors):**
  ![Amazon CloudWatch Alarms & SNS](/images/5-Workshop/aws-console-cloudwatch-alarms.png)
  ![Amazon CloudWatch Dashboard GHN-Pipeline-Ops](/images/5-Workshop/aws-console-cloudwatch-dashboard.png)
- **Trực Quan Hóa BI (Amazon QuickSight — 3.901 đơn, FADR 62.94%, Tỷ lệ hoàn 12.98%, Lead Time 28.37h, SLA 75.52%, 0 PII):**
  ![Amazon QuickSight KPI Dashboard](/images/5-Workshop/aws-console-quicksight.png)
