---
title: "Week 10 Worklog"
date: 2026-12-11
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Implement the **Member 2** core module within the team Workshop: Author the `transformer.py` cleaning logic and the two-level condition expression in `ddb_writer.py`.
* Execute the zero-dependency automated test suite via `run_tests.py`, achieving a 100% pass rate (64/64 tests).
* Run the interactive visual demonstration `demo_member2_pipeline.py` confirming terminal state immunity and delivery retry loop support on DynamoDB.
* Study and evaluate **AWS Lake Formation**: Centralized data governance, fine-grained access control (Table-level, Column-level, and Row-level data filtering).
* Standardize the metadata output schema for handoff to Member 3's Bronze Parquet Lakehouse layer.

---

### Tasks Completed This Week:

| Day | Focus Area | Task Scope & Execution Plan | Key Deliverable |
| :---: | :--- | :--- | :--- |
| **Fri** | **DynamoDB Data Modeling & Transformer** | • Defined DynamoDB Orders table schema: Primary key `pk=ORDER#{code}`, `sk={created_date}`, terminal flag `is_terminal`, and attempt counter `delivery_attempt`.<br>• Implemented `src/lambda/processor/transformer.py`: Classified 7 terminal states, cast numerics to `Decimal` for `boto3` serialization. | • Completed `transformer.py` codebase. |
| **Sat** | **Two-Level State Machine (ddb_writer.py)** | • Implemented two-level DynamoDB `ConditionExpression`: Protecting terminal orders (`is_terminal = true`) and evaluating `delivery_attempt` / `phase_rank`.<br>• Clean routing: Duplicate or stale events return `DUPLICATE` (no-op), avoiding unnecessary SQS DLQ alarms. | • Completed `ddb_writer.py` implementation. |
| **Mon** | **Automated Unit Testing & Visual Demo** | • Executed automated test runner: `python run_tests.py -v`, passing all 64 test cases (**64/64 PASSED**).<br>• Executed interactive demo `scripts/demo_member2_pipeline.py`: Validated 5-step order lifecycle, confirming late-arriving stale messages are safely blocked. | • 100% green test report and detailed execution logs. |
| **Tue** | **Centralized Data Governance (Lake Formation)** | • **Lake Formation Architecture:** Centralized governance abstraction atop S3 and Glue Catalog providing SQL-style database permissions.<br>• **Fine-grained Controls:** Column-level security (masking PII fields) and row-level filtering (restricting data access by branch). | • [AWS Lake Formation Guide](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html)<br>• Data access policy matrix design. |
| **Wed** | **Bronze Lakehouse Contract Handoff** | • Coordinated with Member 3 to finalize the Bronze Parquet record schema.<br>• Exported sample Parquet records containing `event_id`, `order_code`, `status`, `event_time`, `raw_uri` partitioned by `day(ingest_time)`. | • Validated Parquet schema adhering to cross-module contracts. |
| **Thu** | **CDK ProcessingStack Packaging & Review** | • Verified AWS CDK constructs: Configured `ProcessingStack` encompassing Lambda Processor, IAM execution role, SQS FIFO event source mapping, and DynamoDB table.<br>• Team sprint review of Week 10 milestones. | • Deployable CDK stack ready. |

---

### Key Competencies Achieved:

1. **High-Quality Serving Implementation:** Solved out-of-order webhook concurrency using DynamoDB Conditional Writes, maintaining sub-15ms lookup response times.
2. **Enterprise Data Governance:** Mastered centralized policy definitions via AWS Lake Formation to safeguard sensitive enterprise records.
