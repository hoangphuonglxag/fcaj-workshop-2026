---
title: "Week 10 Worklog"
date: 2026-12-11
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives (07/12/2026 - 11/12/2026 | Status: Planned):

* Implement core **Member 2** modules for the team Workshop: `transformer.py` normalization logic and two-level out-of-order protection in `ddb_writer.py`.
* Execute the automated test suite (`run_tests.py`) achieving 100% pass rate (64/64 tests).
* Run the end-to-end visual walkthrough (`demo_member2_pipeline.py`) demonstrating Terminal Immunity and multi-attempt delivery overrides on DynamoDB.
* Study and apply **AWS Lake Formation**: centralized governance with Table-level, Column-level, and Row-level access control.
* Finalize the Bronze Parquet Lakehouse handoff contract and package `ProcessingStack` with AWS CDK.

---

### Weekly Implementation & Study Schedule (Mon - Wed - Fri):

| Day | Focus Area | Detailed Tasks & Implementation Plan | Deliverables / Outcomes |
| :---: | :--- | :--- | :--- |
| **Mon**<br>(07/12) | **DynamoDB Data Model, Transformer & Two-Level State Machine** | • **`Orders` Table & `transformer.py`:** Modeled `pk=ORDER#{code}`, `sk={created_date}`, `is_terminal`, and `delivery_attempt`; classified 7 terminal statuses and converted floats to `Decimal` for `boto3` compatibility.<br>• **`ddb_writer.py` Conditional Writes:** Implemented Two-Level `ConditionExpression` safeguarding `is_terminal = true` while evaluating `delivery_attempt` / `phase_rank`; duplicate or stale events return `DUPLICATE` (no-op) cleanly without polluting SQS DLQ. | • Completed `transformer.py` and `ddb_writer.py` modules. |
| **Wed**<br>(09/12) | **Automated Testing, Visual Demo & AWS Lake Formation** | • **Test Suite & Demo:** Executed `python run_tests.py -v` passing all **64/64 unit tests (PASSED)**; ran `scripts/demo_member2_pipeline.py` proving 5-step order lifecycle handling and stale webhook rejection.<br>• **AWS Lake Formation Governance:** Explored centralized SQL-like permissions (`GRANT SELECT`) over S3 and Glue Data Catalog, Column-level PII masking, and Row-level filtering. | • 100% green test report and demo logs.<br>• [AWS Lake Formation Guide](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html) |
| **Fri**<br>(11/12) | **Bronze Lakehouse Contract Handoff & CDK ProcessingStack** | • **Bronze Parquet Schema:** Coordinated with Member 3 to standardize `event_id`, `order_code`, `status`, `event_time`, `raw_uri`, partitioned by `day(ingest_time)`.<br>• **CDK `ProcessingStack`:** Audited AWS CDK definitions for Lambda Processor, IAM Execution Role, SQS FIFO event source mapping, and DynamoDB Table; completed Week 10 team sync. | • Finalized Serving-to-Lakehouse Parquet contract.<br>• Deployment-ready CDK `ProcessingStack`. |

---

### Key Outcomes & Competencies Achieved:

1. **Production-Grade Serving Engine:** Resolved out-of-order webhook race conditions via DynamoDB Conditional Writes with sub-15 ms lookup latency.
2. **Enterprise Data Governance:** Applied centralized fine-grained access control concepts with AWS Lake Formation to safeguard sensitive business data.
