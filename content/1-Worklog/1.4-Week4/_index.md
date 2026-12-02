---
title: "Week 4 Worklog"
date: 2026-10-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives (26/10/2026 - 30/10/2026 | Status: Completed):

* Master **Serverless Computing** with **AWS Lambda** — the core engine for lightweight micro-batch ETL transformations.
* Build **Event-Driven Architectures** using **S3 Event Notifications** to trigger automated pipelines upon object arrival.
* Package external Python dependencies (`pandas`, `requests`, `pyarrow`) cleanly using **AWS Lambda Layers**.
* Implement observability via **Amazon CloudWatch (Logs, Metrics, Alarms)** to troubleshoot failures and dispatch alerts.
* Automate recurring data workflows using **Amazon EventBridge** scheduled rules.

---

### Weekly Learning & Study Schedule (Mon - Wed - Fri):

| Day | Focus Area | Detailed Study Content & Core Keywords | Recommended Resources & Tools |
| :---: | :--- | :--- | :--- |
| **Mon**<br>(26/10) | **AWS Lambda, Serverless & S3 Event Triggers** | • **Serverless Principles:** Zero OS management, automatic concurrency scaling, millisecond billing; technical quotas (15-min max timeout, 128 MB - 10 GB RAM, up to 10 GB `/tmp`); handler anatomy `def lambda_handler(event, context):`.<br>• **Event-Driven & S3 Triggers:** Polling vs Push Event models; configuring S3 Event Notifications (`s3:ObjectCreated:*`) with Prefix/Suffix filters; IAM Execution Roles for S3 read/write and logging. | • [AWS Lambda Fundamentals](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)<br>• [Using AWS Lambda with Amazon S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html)<br>• [S3 Event JSON Structure](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-content-structure.html) |
| **Wed**<br>(28/10) | **Lambda Layers, Local Python Lab & CloudWatch Monitoring** | • **Lambda Layers & Local Testing:** Packaging shared third-party libraries (`pandas`, `requests`, `pyarrow`) to keep deployment packages lean; writing a local Python script consuming mock `event.json` to convert CSV to JSON/Parquet.<br>• **Amazon CloudWatch:** Capturing logs in Log Groups & Log Streams; tracking core metrics (*Invocations, Duration, Errors, Throttles*); configuring CloudWatch Alarms with Amazon SNS notifications when `Errors > 0`. | • [Working with Lambda Layers](https://docs.aws.amazon.com/lambda/latest/dg/chapter-layers.html)<br>• [Monitoring Lambda with CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatch.html)<br>• [CloudWatch Alarms Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |
| **Fri**<br>(30/10) | **Amazon EventBridge Scheduling & 4-Week Foundations Review** | • **Amazon EventBridge:** Centralized AWS Event Bus; authoring Cron (`cron(0 2 * * ? *)`) and Rate (`rate(1 hour)`) rules to trigger periodic ingestion and audit jobs.<br>• **Foundations Synthesis:** Connect Weeks 1-4 (`IAM -> VPC -> S3/Databases -> Lambda/CloudWatch/EventBridge`) into a complete automated serverless ingestion blueprint. | • [Amazon EventBridge Scheduled Rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html)<br>• [Serverless Data Pipelines on AWS](https://aws.amazon.com/serverless/) |

---

### Key Outcomes & Competencies Achieved:

1. **Serverless Decision-Making:** Clearly distinguish workloads suitable for AWS Lambda (< 15 min, lightweight payloads) versus distributed engines like AWS Glue or EMR.
2. **Event-Driven Architecture:** Architect hands-free automated data ingestion flows triggered natively by S3 uploads.
3. **Operational Observability:** Diagnose pipeline errors swiftly via CloudWatch Logs and enforce automated alerting via Alarms and SNS.
