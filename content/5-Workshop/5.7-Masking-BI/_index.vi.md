---
title: "Masking View (Luật 91/2025) & QuickSight BI"
menuTitle: "Masking View & BI KPIs"
date: 2024-10-01
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

## 1. Che Mờ Dữ Liệu Cá Nhân (PII Masking View)

Để tuân thủ **Luật Bảo vệ Dữ liệu Cá nhân 91/2025/QH15** (Module 04 phối hợp cùng tầng Lakehouse của Module 03), nhóm Analyst / BI không được phép truy vấn trực tiếp bảng gốc `ghn_analytics.orders` mà chỉ truy vấn qua:
- Các bảng **Gold** (0 cột PII): `delivery_kpis`, `shop_daily_kpis`, `route_kpis`.
- View che mờ **`ghn_analytics.orders_masked`** (`sql/05_create_masked_views.sql`):
  - `to_phone` → `090*****89`
  - `to_name` → `N***`
  - Giữ nguyên chuỗi `'REDACTED'` đối với các đơn đã thực thi quyền được xóa (`scripts/redact_order.py --apply`).

---

## 2. Bộ 7 KPI Phân Tích Trên Amazon QuickSight (`quicksight/kpi_queries.sql`)

Kết nối **Amazon Athena v3 Workgroup (`ghn-analytics`)** tới **Amazon QuickSight** để hiển thị 7 nhóm KPI chính:
1. **First-Attempt Delivery Rate (FADR %)**
2. **Return Rate (%)** theo cohort 7–10 ngày
3. **On-Time Delivery Rate (OTDR / SLA %)**
4. **Pick-to-Delivery Lead Time (giờ)**
5. **Shop Leaderboard** (hiệu suất giao hàng theo từng Shop)
6. **Route Heatmap** (tỷ lệ giao thành công và cước phí theo tuyến tỉnh)
7. **Tổng doanh thu cước phí & COD** theo ngày

### Kiểm chứng tự động 7 KPI & Quét 0 rò rỉ PII
```bash
python3 scripts/verify_bi_kpis.py
python3 scripts/scan_pii.py
```
