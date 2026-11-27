---
title: "Week 11 Worklog"
date: 2026-12-18
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Finalize end-to-end system integration for the team Workshop (**GHN Logistics Analytics Platform**): Seamless integration across Webhook Receiver -> SQS FIFO -> Lambda Processor -> DynamoDB & S3 Bronze Parquet -> Athena Iceberg Silver/Gold.
* Study and implement enterprise encryption with **AWS Key Management Service (AWS KMS)** (data at rest and in transit).
* Establish automated **Data Quality** validation using **AWS Glue Data Quality** (DQDL rules).
* Apply cloud financial engineering principles (**FinOps / Cost Optimization**) across the entire Workshop data infrastructure.

---

### Tasks Completed This Week:

| Day | Focus Area | Task Scope & Execution Plan | Key Deliverable |
| :---: | :--- | :--- | :--- |
| **Fri** | **End-to-End Pipeline Integration** | • Integrated all 5 member domains: Webhook simulation -> SQS FIFO -> Processor writing to DynamoDB and S3 Bronze -> Athena v3 MERGE updating Iceberg Silver/Gold.<br>• Verified end-to-end flow, confirming latency from webhook arrival to serving readiness is $< 1$ second. | • Fully synchronized end-to-end data pipeline. |
| **Sat** | **Enterprise Encryption (AWS KMS)** | • **Encryption at Rest:** Evaluated SSE-S3 vs SSE-KMS (Customer Managed Keys - CMK); configured encryption for S3 buckets and DynamoDB tables.<br>• **Encryption in Transit:** Enforced HTTPS / TLS 1.2+ across endpoints via bucket policies matching `aws:SecureTransport = true`. | • [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)<br>• System cryptographic security configuration. |
| **Mon** | **Automated Data Quality Assurance** | • **Data Quality Imperatives:** Preventing null, corrupted, or duplicate payloads from propagating into downstream dashboards.<br>• **AWS Glue Data Quality:** Formulated Data Quality Definition Language (DQDL) assertions: `Completeness "order_code" = 1.0`, `IsUnique "event_id"`, `ColumnValues "shipping_fee" >= 0`.<br>• Automated alerts triggered when data quality scores drop below acceptable thresholds. | • [AWS Glue Data Quality Guide](https://docs.aws.amazon.com/glue/latest/dg/glue-data-quality.html)<br>• DQDL ruleset for order events. |
| **Tue** | **FinOps & Cost Governance** | • **Budget Governance:** Configured **AWS Budgets** to trigger email notifications when expenses reach predefined thresholds.<br>• **Workshop Cost Optimizations:**<br>&emsp; + S3: Snappy-compressed Parquet + Partitioning + Lifecycle transitions to Glacier after 90 days.<br>&emsp; + DynamoDB: On-Demand Capacity Mode ensuring zero idle maintenance costs.<br>&emsp; + Athena: Enforcing per-query scan limits within the designated Workgroup. | • [AWS Well-Architected Framework: Cost Optimization](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)<br>• Cost estimation model for the platform. |
| **Wed** | **Load Testing & Fault Tolerance** | • Coordinated with Member 5 to execute stress-testing scripts: Concurrently firing thousands of simulated orders to confirm zero throttling.<br>• Audited CloudWatch Alarms and validated SQS Dead-Letter Queue (DLQ) behavior. | • High-load resilience test report. |
| **Thu** | **Synthesis & Final Week Preparation** | • Team milestone review: Confirmed 100% technical delivery of all Workshop components.<br>• Prepared sprint backlog for Week 12 to finalize the comprehensive Internship Report. | • Week 12 execution plan. |

---

### Key Competencies Achieved:

1. **Production System Integration:** End-to-end execution of the GHN Logistics Analytics Platform spanning ingestion, real-time serving, lakehouse storage, and analytics.
2. **Security & Quality Engineering:** Mastered data encryption with AWS KMS, automated quality validation with Glue Data Quality, and cost optimization via FinOps principles.
