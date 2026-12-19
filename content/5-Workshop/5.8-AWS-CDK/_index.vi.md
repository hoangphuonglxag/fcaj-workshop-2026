---
title: "Hạ Tầng AWS CDK (Python) & Step Functions (AnalyticsStack)"
menuTitle: "AWS CDK & Step Functions"
date: 2024-10-01
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

> **Trạng thái hiện tại:** Toàn bộ 5 CDK Stack (`BaseStack`, `IngestionStack`, `ProcessingStack`, `AnalyticsStack`, `MonitoringStack`) đã hoàn thiện mã nguồn Python, vượt qua bộ kiểm thử template assertion (`tests/test_analytics_stack.py`) và `cdk synth`, hiện đang trong quá trình deploy lên môi trường AWS Staging.

---

## 1. Cấu Trúc `cdk/stacks/analytics_stack.py` (Member 3 Sở Hữu)

`AnalyticsStack` khai báo tự động toàn bộ hạ tầng Lakehouse trên AWS:
1. **AWS Glue Data Catalog:** Khai báo 2 database `ghn_analytics` (Silver/Gold Iceberg) và `bronze_staging`.
2. **Amazon Athena Engine v3 Workgroup (`ghn-analytics`):**
   - Bật `enforce_work_group_configuration = True` và `publish_cloud_watch_metrics_enabled = True`.
   - Giới hạn cứng chi phí quét **`bytes_scanned_cutoff_per_query = 10 GB`** chống query lỗi quét toàn bộ dữ liệu.
   - Tự động chuyển đổi câu lệnh SQL từ cú pháp Trino local sang Athena v3 và tiêm cửa sổ Partition Pruning `created_date >= current_date - INTERVAL '14' DAY` qua hàm `_load_athena_sql()`.
3. **Hai AWS Step Functions State Machines tách biệt khung giờ:**
   - **`LakehouseCurationStateMachine`:** Chạy mỗi giờ (EventBridge phút `:15`), điều phối tuần tự: `BronzeProjector Lambda` → `MERGE order_events` → `MERGE orders` → `Refresh Gold KPIs`.
   - **`LakehouseMaintenanceStateMachine`:** Chạy hằng ngày lúc `02:00 AM ICT` (`19:00 UTC`), thực thi `DELETE` buffer cũ → `OPTIMIZE BIN_PACK` → `VACUUM`.

---

## 2. Lệnh Đóng Gói, Kiểm Chứng & Triển Khai AWS CDK

```bash
# Kiểm tra biến môi trường và đóng gói Lambda
python3 scripts/validate_env.py
python3 scripts/build_lambdas.py

# Tổng hợp CloudFormation templates từ Python CDK
cdk synth --app "python cdk/app.py" --quiet

# Chạy unit test kiểm chứng cấu hình AnalyticsStack (Workgroup, Step Functions, EventBridge)
pytest tests/test_analytics_stack.py -v

# Triển khai toàn bộ stack lên AWS (khi deploy chính thức)
cdk deploy --all --app "python cdk/app.py"
```

---

## 3. Minh Chứng Triển Khai Trên AWS Management Console

Dưới đây là các ảnh chụp thực tế tài nguyên đã triển khai thành công trên AWS Region `ap-southeast-1`:

- **AWS CloudFormation (5 CDK Stacks `CREATE_COMPLETE` / `UPDATE_COMPLETE`):**
  ![AWS CloudFormation 5 Stacks](/images/5-Workshop/aws-console-cloudformation.png)

- **AWS Step Functions (`LakehouseCurationStateMachine` & `LakehouseMaintenanceStateMachine` — Chạy xanh `Succeeded`):**
  ![Danh sách AWS Step Functions State Machines](/images/5-Workshop/aws-console-stepfunctions-list.png)
  ![AWS Step Functions Curation Execution Succeeded](/images/5-Workshop/aws-console-stepfunctions.png)

- **Amazon Athena v3 & Apache Iceberg (`orders_masked` — chỉ quét `2.12 KB` trên 3.901 đơn, đa shop, `delivery_attempt` 1 & 2, che mờ PII `K***` / `098*****55`):**
  ![Amazon Athena v3 Query Result](/images/5-Workshop/aws-console-athena-iceberg.png)
