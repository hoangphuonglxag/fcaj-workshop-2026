---
title: "Tầng Gold KPIs & Bảo Trì Iceberg (OPTIMIZE / VACUUM)"
menuTitle: "Gold KPIs & Maintenance"
date: 2024-10-01
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## 1. Tổng Hợp Tầng Gold (0 Cột PII)

Từ tầng Silver đã chuẩn hóa, pipeline chạy lệnh `MERGE INTO` nguyên tử (`sql/07_refresh_gold_kpis.sql`, `sql/09_refresh_shop_daily_kpis.sql`, `sql/10_refresh_route_kpis.sql`) để tổng hợp 3 bảng Gold phục vụ BI:
- `ghn_analytics.delivery_kpis`: Tổng đơn, số đơn giao thành công, hoàn hàng, giao thất bại, **FADR** (First-Attempt Delivery Rate), **Return Rate**, **Avg Lead Time (hours)**, tổng COD và cước phí theo ngày.
- `ghn_analytics.shop_daily_kpis`: Bảng xếp hạng hiệu suất theo từng Shop (`Shop Leaderboard`).
- `ghn_analytics.route_kpis`: Ma trận hiệu suất và tỷ lệ SLA theo tuyến tỉnh/thành (`Route Heatmap`).

### Chạy pipeline Silver + Gold ở Local
```bash
python3 scripts/run_lakehouse_local.py --date $(date -u +%F) --gold
```

---

## 2. Bảo Trì Iceberg Hàng Ngày (`sql/04_maintenance.sql`)

Do các đợt `MERGE` hằng giờ tạo ra nhiều file Parquet nhỏ (small files problem) và tích lũy snapshot metadata, bảng Iceberg cần được nén và dọn dẹp định kỳ vào **02:00 AM ICT** (tách hoàn toàn khỏi khung giờ `MERGE` để tránh xung đột commit **Iceberg OCC**):

```sql
-- 1. Dọn rolling buffer của Staging (> 7 ngày) và Quarantine (> 30 ngày)
DELETE FROM bronze_staging.normalized_orders
WHERE ingest_time < current_timestamp - INTERVAL '7' DAY;

DELETE FROM bronze_staging.quarantine_records
WHERE ingest_time < current_timestamp - INTERVAL '30' DAY;

-- 2. Gộp file Parquet nhỏ (Bin-pack Compaction)
OPTIMIZE ghn_analytics.orders REWRITE DATA USING BIN_PACK;
OPTIMIZE ghn_analytics.order_events REWRITE DATA USING BIN_PACK;
OPTIMIZE ghn_analytics.delivery_kpis REWRITE DATA USING BIN_PACK;

-- 3. Xóa các snapshot lịch sử quá hạn (> 7 ngày)
VACUUM ghn_analytics.orders;
VACUUM ghn_analytics.order_events;
VACUUM ghn_analytics.delivery_kpis;
```

Chạy tương đương trên Trino local:
```bash
python3 scripts/run_lakehouse_local.py --maintain --retention 7d
```
