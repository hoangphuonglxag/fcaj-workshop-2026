---
title: "Week 9 Worklog"
date: 2026-12-04
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Master **Workflow Orchestration** principles in modern data engineering using **Apache Airflow** and **Amazon MWAA (Managed Workflows for Apache Airflow)**.
* Understand the paradigm of **Data Pipelines as Code** modeled through **DAGs (Directed Acyclic Graphs)**.
* Kick off the team Workshop project: Finalize the **GHN Logistics Analytics Platform Proposal** and take ownership of **Member 2: Real-time Serving & State Machine Engineer**.
* Set up a local Apache Airflow sandbox environment using Docker Compose on personal machines.

---

### Core Learning Topics & Research Modules This Week:

| Day | Focus Area | Detailed Study Topics & Core Keywords | Recommended Resources & Study Tools |
| :---: | :--- | :--- | :--- |
| **Fri** | **Workflow Orchestration Principles** | • **Why Cron Schedulers Fall Short:** Managing inter-task dependencies, automated backoff retries, and historical data backfilling.<br>• **DAG Fundamentals (Directed Acyclic Graph):** Graphical representation of directed task execution workflows.<br>• **Airflow Components:** Scheduler, Webserver UI, Celery Workers, MetaDatabase, and message queues. | • [Data Orchestration Concepts](https://aws.amazon.com/what-is/data-orchestration/)<br>• [Apache Airflow Core Concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/index.html) |
| **Sat** | **Airflow Architecture & DAG Authoring** | • **DAG Building Blocks:** Operators (PythonOperator, BashOperator, S3CreateObjectOperator), Sensors (pausing until S3 files land), XComs.<br>• **Code Patterns:** Declaring `default_args`, `schedule_interval`, and bitshift dependency syntax `task_a >> [task_b, task_c] >> task_d`. | • [Authoring Airflow DAGs Tutorial](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/fundamentals.html)<br>• [Airflow AWS Provider Documentation](https://airflow.apache.org/docs/apache-airflow-providers-amazon/stable/index.html) |
| **Mon** | **Amazon MWAA (Managed Workflows for Airflow)** | • **Managed Service Model:** Managed provisioning, automatic Celery worker autoscaling, and native integration with IAM and CloudWatch Logs.<br>• **Deployment Flow:** Storing DAG files, `requirements.txt` dependencies, and custom `plugins.zip` inside a dedicated Amazon S3 bucket. | • [Amazon MWAA User Guide](https://docs.aws.amazon.com/mwaa/latest/userguide/what-is-mwaa.html)<br>• [MWAA Best Practices Guide](https://docs.aws.amazon.com/mwaa/latest/userguide/best-practices.html) |
| **Tue** | **Team Workshop Project Kickoff** | • 5-member team alignment: Review Architecture v5.0 of the **GHN Logistics Analytics Platform**.<br>• Formally accept ownership of **Member 2**: Real-time Serving & DynamoDB Order State Machine.<br>• Align data contract schemas with the Tech Lead and teammates. | • Project documents: `docs/PROPOSAL.md` and `docs/TEAM_TIMELINE.md`. |
| **Wed** | **Local Airflow Hands-on with Docker** | • Download standard Apache Airflow `docker-compose.yaml`.<br>• Launch local Airflow cluster using `docker compose up -d`.<br>• Author an end-to-end Python DAG: Ingest sample data, perform transformations, write Parquet, and inspect Graph View at `http://localhost:8080`. | • [Running Airflow in Docker Guide](https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html)<br>• Hands-on: Building a complete local ETL DAG |
| **Thu** | **Synthesis & Sprint Planning** | • Synthesize Airflow competencies and organize development milestones for Member 2 modules in Week 10. | • Milestone progress report. |

---

### Target Outcomes & Competency Checklist:

1. **DAG Authoring Fluency:** Confidently write modular Python DAGs on Apache Airflow featuring robust error handling, retries, and task dependencies.
2. **Smooth Workshop Execution:** Clear understanding of project domain boundaries and individual deliverables within the team.
