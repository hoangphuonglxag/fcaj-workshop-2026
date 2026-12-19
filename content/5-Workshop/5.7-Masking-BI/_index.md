---
title: "Masking Views (Law 91/2025) & QuickSight BI"
menuTitle: "Masking View & BI KPIs"
date: 2024-10-01
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

## 1. PII Masking View for BI Analysts

To enforce compliance with **Vietnam Personal Data Protection Law 91/2025/QH15** (Module 04 integrated with Module 03 Lakehouse tables), BI consumers are restricted from querying raw `ghn_analytics.orders` and instead query:
- Zero-PII **Gold tables**: `delivery_kpis`, `shop_daily_kpis`, `route_kpis`.
- The masked view **`ghn_analytics.orders_masked`** (`sql/05_create_masked_views.sql`):
  - `to_phone` → `090*****89`
  - `to_name` → `N***`
  - Preserves `'REDACTED'` values after executing Right-to-be-Forgotten (`scripts/redact_order.py --apply`).

---

## 2. Seven Operational KPIs in Amazon QuickSight (`quicksight/kpi_queries.sql`)

Connected via **Amazon Athena v3 Workgroup (`ghn-analytics`)**, the QuickSight dashboard surfaces 7 core metrics:
1. **First-Attempt Delivery Rate (FADR %)**
2. **Return Rate (%)** on matured 7–10 day cohorts
3. **On-Time Delivery Rate (OTDR / SLA %)**
4. **Pick-to-Delivery Lead Time (hours)**
5. **Shop Leaderboard**
6. **Route Heatmap** (province-to-province SLA & delivery rate)
7. **Daily Shipping Fee & COD Volume**

### Automated BI KPI & Zero-PII Verification
```bash
python3 scripts/verify_bi_kpis.py
python3 scripts/scan_pii.py
```
