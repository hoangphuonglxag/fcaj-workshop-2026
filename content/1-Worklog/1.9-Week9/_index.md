---
title: "Week 9 Worklog"
date: 2026-12-04
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives (30/11/2026 - 04/12/2026 | Status: Completed):

* Master **Workflow Orchestration** using **Apache Airflow** and **Amazon MWAA (Managed Workflows for Apache Airflow)**.
* Complete hands-on Data Lake ingestion automation via **AWS Lake Formation Blueprints** on AWS Skill Builder.
* Complete the **Building a Data Warehouse Solution** course on AWS Skill Builder: mastering **Amazon Redshift Advisor**, **Redshift Streaming Ingestion (Materialized Views)**, **Amazon QuickSight (Datasets & SPICE)**, and benchmarking Ingestion, ETL, OLAP, and Serving layers.
* Kick off core code implementation for the **GHN Logistics Analytics Platform** team Workshop as **Member 2: Real-time Serving & State Machine Engineer**.

---

### Weekly Learning & Project Schedule (Mon - Wed - Fri):

| Day | Focus Area | Detailed Study Content & Tasks | Status & Deliverables |
| :---: | :--- | :--- | :--- |
| **Mon**<br>(30/11) | **Workflow Orchestration, Apache Airflow & Amazon MWAA** | • **Beyond Cron Jobs:** Task dependencies, automated retries, historical backfills; **DAG** concepts and Airflow architecture (Scheduler, Webserver, Celery Workers, Metadata DB).<br>• **DAG Authoring & Amazon MWAA:** Working with Operators (`PythonOperator`, `BashOperator`, `S3CreateObjectOperator`), Sensors, XComs, `default_args`, and `task_a >> [task_b, task_c] >> task_d`; exploring managed **Amazon MWAA** deployments via S3. | • **Completed (30/11)**<br>• [Apache Airflow Core Concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/index.html)<br>• [Amazon MWAA User Guide](https://docs.aws.amazon.com/mwaa/latest/userguide/what-is-mwaa.html) |
| **Wed**<br>(02/12) | **Lab: Automate Data Lake Creation using AWS Lake Formation Blueprints** | • **AWS Skill Builder Self-Paced Lab:** Automated relational database (Amazon RDS) ingestion into an Amazon S3 Data Lake using **AWS Lake Formation Blueprints** instead of manually configuring standalone Glue jobs and crawlers.<br>• **Hands-on Workflow:** Configured an **AWS Glue JDBC Connection** to RDS -> Selected a Blueprint template (*Database Snapshot / Incremental Database*) -> Auto-generated an **AWS Glue Workflow (Triggers, Crawlers, ETL Jobs)** -> Monitored DAG execution -> Queried and verified newly cataloged S3 tables in **Amazon Athena**.<br>• **Report Update (02/12):** Standardized all 12 Worklog weeks to Mon-Wed-Fri and enabled `buildFuture = true` in Hugo. | • **Completed (02/12)**<br>• [Lab: AWS Lake Formation Blueprints](https://lab.builder-labs.skillbuilder.aws/sa/lab/arn%3Aaws%3Alearningcontent%3Aus-east-1%3A470679935125%3Ablueprintversion%2FSPL-BE-200-ANDED2-1%3A1.0.6-0244da91/en-US)<br>• [Completion Certificate (Google Drive)](https://drive.google.com/drive/folders/1gv_LUholWrmcCkfjnFeojdfrbCGuyN_b) |
| **Fri**<br>(04/12) | **Course: Building a Data Warehouse Solution, OLAP/Streaming Benchmarks & Workshop Kickoff** | • **Completed AWS Skill Builder Course:** Studied automated tuning via **Amazon Redshift Advisor**, low-latency **Redshift Streaming Ingestion (Materialized Views)**, authoring **Amazon QuickSight Datasets**, and managing **SPICE** in-memory capacity.<br>• **Modern Data Platform Synthesis:**<br>&emsp; + **MPP Execution Lifecycle:** Receive SQL -> Coordinator parses & plans -> Distribute tasks -> Parallel node execution -> Aggregate results -> Return response.<br>&emsp; + **OLAP Engine Comparison:** Evaluated Redshift, Snowflake, BigQuery, Databricks, ClickHouse, Apache Doris, StarRocks, Trino, DuckDB, Iceberg+Spark, and Fabric across SQL OLAP, real-time capability, BI concurrency, and operational complexity.<br>&emsp; + **Streaming, ETL & Serving Layers:** Contrasted **Kinesis Data Streams**, **Data Firehose**, and **Amazon MSK (Managed Kafka)**; ETL (**Amazon EMR with Spark/Hive/Iceberg, AWS Glue**); Serving/Consumption (**QuickSight + SPICE, Athena, Redshift, DynamoDB**).<br>• **HelloWorld Group Sync:** Reviewed Architecture v5.0 of the **GHN Logistics Analytics Platform** and locked Member 2 data contracts ahead of Week 10 development. | • **Completed (04/12)**<br>• [Redshift Advisor Recommendations](https://docs.aws.amazon.com/redshift/latest/dg/advisor-recommendations.html)<br>• [Redshift Streaming Ingestion](https://docs.aws.amazon.com/redshift/latest/dg/materialized-view-streaming-ingestion.html)<br>• [QuickSight Datasets & SPICE](https://docs.aws.amazon.com/quicksight/latest/user/managing-spice-capacity.html)<br>• [Completion Certificates (Google Drive)](https://drive.google.com/drive/folders/1gv_LUholWrmcCkfjnFeojdfrbCGuyN_b) |

---

### Key Outcomes & Competencies Achieved:

1. **Automated Data Lake Ingestion:** Confidently apply AWS Lake Formation Blueprints to auto-provision Glue Workflows ingesting RDS tables into S3 and verify outputs with Athena.
2. **Data Warehousing & BI Serving Mastery:** Deep understanding of MPP execution, Redshift Advisor, Streaming Ingestion into Materialized Views, QuickSight SPICE capacity management, and trade-offs across modern OLAP/Streaming engines.
3. **Workshop Implementation Readiness:** Locked end-to-end interface contracts for the Member 2 Real-time Serving & State Machine module.

---

### Completion Certificates & Evidence:

* **AWS Skill Builder Certificates Folder (Google Drive):** [View Completion Certificates](https://drive.google.com/drive/folders/1gv_LUholWrmcCkfjnFeojdfrbCGuyN_b)
