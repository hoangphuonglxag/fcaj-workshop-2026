---
title: "Week 10 Worklog"
date: 2026-12-11
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives (07/12/2026 - 11/12/2026 | Status: Completed):

* Implement core **Member 2** modules for the team Workshop: `transformer.py` normalization logic and two-level out-of-order protection in `ddb_writer.py`.
* Execute the automated test suite (`run_tests.py`) achieving 100% pass rate (64/64 tests) and run the visual walkthrough (`demo_member2_pipeline.py`).
* Build upon Week 9's **AWS Lake Formation Blueprints** lab to implement **Fine-Grained Access Control**: Table-level, Column-level PII protection, and Row-level filtering.
* Finalize the Bronze Parquet Lakehouse handoff contract with Member 3 and package `ProcessingStack` with AWS CDK.

---

### Weekly Implementation & Study Schedule (Mon - Wed - Fri):

| Day | Focus Area | Detailed Tasks & Implementation Plan | Deliverables / Outcomes |
| :---: | :--- | :--- | :--- |
| **Mon**<br>(07/12) | **DynamoDB Data Model, Transformer & Two-Level State Machine** | • **`Orders` Table & `transformer.py`:** Modeled `pk=ORDER#{code}`, `sk={created_date}`, `is_terminal`, and `delivery_attempt`; classified 7 terminal statuses and converted floats to `Decimal` for `boto3` compatibility.<br>• **`ddb_writer.py` Conditional Writes:** Implemented Two-Level `ConditionExpression` safeguarding `is_terminal = true` while evaluating `delivery_attempt` / `phase_rank`; duplicate or stale events return `DUPLICATE` (no-op) cleanly without polluting SQS DLQ. | • Completed `transformer.py` and `ddb_writer.py` modules. |
| **Wed**<br>(09/12) | **Automated Testing, Visual Demo & Lake Formation Access Control** | • **Test Suite & Demo:** Execute `python run_tests.py -v` passing all **64/64 unit tests (PASSED)**; run `scripts/demo_member2_pipeline.py` proving 5-step order lifecycle handling and stale webhook rejection.<br>• **Advanced AWS Lake Formation Governance:** Extending Week 9's Blueprints lab, configure centralized permissions (`GRANT SELECT`), Column-level restrictions hiding PII (`to_phone`, `to_name`, `to_address` under Law 91/2025/QH15), and pair with `ghn_analytics.orders_masked`. | • 100% green test report and demo logs.<br>• Lake Formation permission matrix & BI masking view. |
| **Fri**<br>(11/12) | **Bronze Lakehouse Contract Handoff & CDK ProcessingStack** | • **Bronze Parquet Schema:** Coordinate with Member 3 to standardize `event_id`, `order_code`, `status`, `event_time`, `raw_uri`, partitioned by `day(ingest_time)`.<br>• **CDK `ProcessingStack`:** Audit AWS CDK definitions for Lambda Processor, IAM Execution Role, SQS FIFO event source mapping, and DynamoDB Table; hold Week 10 team sync. | • Finalized Serving-to-Lakehouse Parquet contract.<br>• Deployment-ready CDK `ProcessingStack`. |

---

### Key Outcomes & Competencies Achieved:

1. **Production-Grade Serving Engine:** Resolve out-of-order webhook race conditions via DynamoDB Conditional Writes with sub-15 ms lookup latency.
2. **End-to-End Lake Formation Proficiency:** Combine automated Blueprints ingestion (Week 9) with fine-grained column/row governance and PII masking (Week 10).
3. **Continuous AWS Skill Builder Learning:** Completed additional online modules in the **Data Engineer Learning Plan** — view [Skill Builder (DE Learning Plan) — Certificates (Google Drive)](https://drive.google.com/drive/folders/1gv_LUholWrmcCkfjnFeojdfrbCGuyN_b).
