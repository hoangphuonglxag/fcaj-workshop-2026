---
title: "Week 9 Worklog"
date: 2026-12-02
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives (30/11/2026 - 04/12/2026 | Status: Current Week - Updated 02/12/2026):

* Master **Workflow Orchestration** using **Apache Airflow** and **Amazon MWAA (Managed Workflows for Apache Airflow)**.
* Author **Data Pipelines as Code** structured as **DAGs (Directed Acyclic Graphs)**.
* Run Apache Airflow locally via Docker Compose and standardize the entire 12-week Worklog schedule to **Mon - Wed - Fri**.
* Kick off core implementation of the **GHN Logistics Analytics Platform** team Workshop as **Member 2: Real-time Serving & State Machine Engineer**.

---

### Weekly Learning & Project Schedule (Mon - Wed - Fri):

| Day | Focus Area | Detailed Study Content & Tasks | Status & Deliverables |
| :---: | :--- | :--- | :--- |
| **Mon**<br>(30/11) | **Workflow Orchestration & Authoring Apache Airflow DAGs** | • **Beyond Cron Jobs:** Task dependencies, automated retries, historical backfills; **DAG** concepts and Airflow components (Scheduler, Webserver, Celery Workers, Metadata DB).<br>• **DAG Authoring:** Operators (`PythonOperator`, `BashOperator`, `S3CreateObjectOperator`), Sensors, XComs; configuring `default_args`, `schedule_interval`, and execution flows (`task_a >> [task_b, task_c] >> task_d`). | • **Completed (30/11)**<br>• [Apache Airflow Core Concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/index.html)<br>• [Authoring Airflow DAGs](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/fundamentals.html) |
| **Wed**<br>(02/12) | **Amazon MWAA, Local Airflow Docker Lab & Worklog Standardization** | • **Amazon MWAA:** Fully managed AWS Airflow with auto-scaling Celery workers, IAM Role integration, and CloudWatch Logs; deploying DAGs and `requirements.txt` via S3.<br>• **Local Docker Lab:** Launched local Airflow (`docker compose up -d`), built a sample Pandas-to-Parquet ETL DAG, and verified Graph View at `http://localhost:8080`.<br>• **Report Update (02/12):** Reorganized all 12 bilingual Worklog weeks strictly to **Mon - Wed - Fri** with exact calendar dates through the current week and enabled full Hugo page rendering. | • **In Progress Today (02/12)**<br>• [Amazon MWAA User Guide](https://docs.aws.amazon.com/mwaa/latest/userguide/what-is-mwaa.html)<br>• Standardized all 24 Worklog pages on the report site |
| **Fri**<br>(04/12) | **Team Workshop Implementation Kickoff & Member 2 Contracts** | • **5-Member Team Sync (HelloWorld Group):** Finalize Architecture v5.0 review for the **GHN Logistics Analytics Platform** (Webhook-first, SQS FIFO, DynamoDB Serving, Athena v3 Iceberg Lakehouse).<br>• **Lock Member 2 Contracts:** Align SQS FIFO inbound payloads and DynamoDB / Bronze Parquet outbound schemas with the Techlead and Member 3 ahead of Week 10 development. | • **Planned (04/12)**<br>• Team docs: `docs/PROPOSAL.md`, `docs/TEAM_TIMELINE.md`<br>• Week 10 Member 2 engineering checklist |

---

### Key Outcomes & Competencies Achieved:

1. **DAG Engineering Fluency:** Design and code resilient Python DAGs managing dependencies and failure retries.
2. **Implementation Readiness:** Lock end-to-end interface contracts for the Member 2 Real-time Serving & State Machine module.
