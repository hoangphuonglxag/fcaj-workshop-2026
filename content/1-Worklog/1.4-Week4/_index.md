---
title: "Week 4 Worklog"
date: 2026-10-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Master the fundamentals of **Serverless Computing** with **AWS Lambda** — the core service for lightweight micro-batch ETL pipelines.
* Deeply understand **Event-driven Architecture**: Triggering automated processing via **S3 Event Notifications**.
* Learn dependency packaging strategies (Python dependencies like Pandas, Requests, PyArrow) using **AWS Lambda Layers**.
* Utilize **Amazon CloudWatch (Logs, Metrics, Alarms)** for centralized logging, performance metrics tracking, and error alerting.
* Automate scheduled batch workflows (Cron jobs) using **Amazon EventBridge**.
* Test and develop Lambda handler code locally in Python using mock S3 event payloads.

---

### Core Learning Topics & Research Modules This Week:

| Day | Focus Area | Detailed Study Topics & Core Keywords | Recommended Resources & Study Tools |
| :---: | :--- | :--- | :--- |
| **Fri** | **AWS Lambda & Serverless Foundations** | • **Serverless Paradigm:** Zero server management, continuous automated scaling (concurrency), pay-per-millisecond execution duration.<br>• **Core Technical Specifications:** Execution timeout (maximum 15 minutes), memory sizing (128 MB to 10 GB RAM), ephemeral scratch storage (`/tmp`: up to 10 GB).<br>• **Handler Syntax:** Anatomy of `def lambda_handler(event, context):` — inspecting the `event` payload and runtime `context`. | • [AWS Lambda Fundamentals](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)<br>• [Lambda Execution Environment Lifecycle](https://docs.aws.amazon.com/lambda/latest/dg/runtimes-context.html) |
| **Sat** | **Event-driven Pipelines & S3 Triggers** | • **Push vs Pull Models:** Polling mechanisms versus asynchronous event-driven invocations.<br>• **S3 Event Notifications:** Triggering executions on object creation (`s3:ObjectCreated:*`), filtering by prefix (`raw/`) or suffix (`.csv`).<br>• **Lambda Execution IAM Role:** Authorizing Lambda execution via `AWSLambdaBasicExecutionRole` and granting S3 read/write permissions. | • [Using AWS Lambda with Amazon S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html)<br>• [S3 Event Message Structure Sample](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-content-structure.html) |
| **Mon** | **Lambda Layers & Code Optimization** | • **Deployment Package Sizing:** Dealing with Lambda's standard package limits when external packages (`pandas`, `requests`, `pyarrow`) are needed.<br>• **Lambda Layers:** Modular zip archives containing libraries shared across multiple functions to keep function codebases minimal.<br>• **Local Python Development:** Writing a local Python script accepting a mock `event.json`, processing a sample CSV, and outputting clean JSON/Parquet. | • [Working with Lambda Layers](https://docs.aws.amazon.com/lambda/latest/dg/chapter-layers.html)<br>• [AWS Data Wrangler / AWS SDK for pandas](https://aws-sdk-pandas.readthedocs.io/) |
| **Tue** | **Logging & Monitoring with CloudWatch** | • **Amazon CloudWatch Logs:** Automatic log ingestion from stdout `print()` statements into organized **Log Groups** and **Log Streams**.<br>• **Key Operational Metrics:** Monitoring pipeline health through *Invocations*, *Duration*, *Errors*, and *Throttles*.<br>• **CloudWatch Alarms:** Configuring threshold alerts (e.g., triggering if `Errors > 0` over a 5-minute evaluation window to send email alerts via Amazon SNS). | • [Monitoring Lambda with CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatch.html)<br>• [Amazon CloudWatch Alarms Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |
| **Wed** | **Automated Scheduling with EventBridge** | • **Amazon EventBridge Overview:** AWS's central serverless event bus service.<br>• **Scheduled Rules (Cron Jobs):** Configuring schedule expressions using Cron syntax (`cron(0 2 * * ? *)`) or Rate expressions (`rate(1 hour)`).<br>• **Data Engineering Use Case:** Triggering nightly scraping jobs or running scheduled data freshness checks. | • [Amazon EventBridge Scheduled Rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html)<br>• [Cron Expressions on AWS Reference](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-cron-expressions.html) |
| **Thu** | **Foundational Synthesis & Review** | • End-to-end synthesis of the 4 foundational weeks: IAM -> VPC -> S3/Databases -> Lambda/CloudWatch.<br>• Diagram complete automated flow: Data upload -> S3 Raw -> Event Notification -> Lambda processing -> S3 Curated & CloudWatch audit logging.<br>• Assess readiness to progress into advanced Big Data and Data Engineering topics (AWS Glue, Athena, EMR, Redshift). | • [Serverless Data Pipelines on AWS Reference](https://aws.amazon.com/serverless/) |

---

### Target Outcomes & Competency Checklist:

1. **Serverless Discernment:** Understand both strengths and constraints of AWS Lambda; know when Lambda suffices (lightweight payloads, under 15 mins) versus when to use AWS Glue or EMR for multi-gigabyte/terabyte scale.
2. **Event-driven Mindset:** Capable of designing fully automated ingestion pipelines requiring zero manual operational intervention.
3. **Observability Skills:** Efficiently navigate CloudWatch Logs to triage pipeline failures and set up automated failure alerts.
