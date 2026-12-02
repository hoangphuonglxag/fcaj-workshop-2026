---
title: "Week 11 Worklog"
date: 2026-12-18
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives (14/12/2026 - 18/12/2026 | Status: Planned):

* Complete end-to-end system integration for the team Workshop (**GHN Logistics Analytics Platform**): Webhook Receiver -> SQS FIFO -> Lambda Processor -> DynamoDB & S3 Bronze Parquet -> Athena Iceberg Silver/Gold.
* Implement enterprise encryption using **AWS Key Management Service (AWS KMS)** for data at rest and in transit.
* Enforce automated **Data Quality** validations with **AWS Glue Data Quality** (DQDL rulesets).
* Conduct load and chaos testing while applying **FinOps / Cloud Cost Optimization** controls across the platform.

---

### Weekly Implementation & Study Schedule (Mon - Wed - Fri):

| Day | Focus Area | Detailed Tasks & Implementation Plan | Deliverables / Outcomes |
| :---: | :--- | :--- | :--- |
| **Mon**<br>(14/12) | **End-to-End Pipeline Integration & AWS KMS Encryption** | • **Full 5-Domain Integration:** Connected simulated webhooks -> SQS FIFO -> Processor writing to DynamoDB & S3 Bronze -> Athena v3 `MERGE INTO` updating Iceberg Silver/Gold; verified end-to-end serving latency under 1 second.<br>• **Enterprise Encryption (AWS KMS):** Evaluated SSE-S3 vs SSE-KMS (CMK); enabled Encryption at Rest on S3/DynamoDB and enforced TLS 1.2+ in transit (`aws:SecureTransport = true`) via Bucket Policies. | • Synchronized end-to-end Workshop pipeline.<br>• [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |
| **Wed**<br>(16/12) | **Automated Data Quality & FinOps Cost Optimization** | • **AWS Glue Data Quality (DQDL):** Authored assertions (`Completeness "order_code" = 1.0`, `IsUnique "event_id"`, `ColumnValues "shipping_fee" >= 0`) with automated threshold alerting.<br>• **FinOps Controls:** Configured **AWS Budgets** alerts at 80%; combined Snappy Parquet, partitioning, and S3 Lifecycle rules; adopted DynamoDB On-Demand pricing and enforced `10 GB` per-query scan cutoffs in Athena Workgroups. | • Production DQDL ruleset.<br>• [AWS Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)<br>• Monthly cost projection (~$40/month) |
| **Fri**<br>(18/12) | **Chaos Testing & Technical Workshop Sign-Off** | • **Chaos & Load Testing:** Partnered with Member 5 to run all 6 resilience scenarios (TC-01 through TC-06) under concurrent load, verifying zero throttling, CloudWatch Alarms, and SQS DLQ capture.<br>• **Week 11 Sign-Off:** Held team retrospective confirming 100% completion of technical milestones and prepared the Week 12 Internship Report checklist. | • Verified Chaos Test stability report.<br>• Week 12 Internship Report plan. |

---

### Key Outcomes & Competencies Achieved:

1. **Full-Stack Lakehouse Operation:** Delivered a cohesive GHN Logistics Analytics Platform spanning ingestion, sub-second serving, Iceberg storage, and BI analytics.
2. **Security, Quality & Cost Discipline:** Applied AWS KMS encryption, automated Glue Data Quality rules, and Well-Architected FinOps guardrails.
