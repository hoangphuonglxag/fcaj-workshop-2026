---
title: "AWS CDK (Python) & Step Functions (AnalyticsStack)"
menuTitle: "AWS CDK & Step Functions"
date: 2024-10-01
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

> **Current Status:** All 5 AWS CDK stacks (`BaseStack`, `IngestionStack`, `ProcessingStack`, `AnalyticsStack`, `MonitoringStack`) are complete, pass CloudFormation template assertion tests (`tests/test_analytics_stack.py`) and `cdk synth`, and are currently being deployed to AWS Staging.

---

## 1. Inside `cdk/stacks/analytics_stack.py` (Member 3 Ownership)

`AnalyticsStack` provisions the entire Serverless Lakehouse stack as code:
1. **AWS Glue Data Catalog:** Registers `ghn_analytics` (Silver/Gold Iceberg) and `bronze_staging`.
2. **Amazon Athena Engine v3 Workgroup (`ghn-analytics`):**
   - Enforces `enforce_work_group_configuration = True` and `publish_cloud_watch_metrics_enabled = True`.
   - Applies a hard cost guardrail: **`bytes_scanned_cutoff_per_query = 10 GB`**.
   - Automatically converts local Trino SQL to Athena v3 dialect and injects rolling partition pruning (`created_date >= current_date - INTERVAL '14' DAY`) via `_load_athena_sql()`.
3. **Two Non-Overlapping AWS Step Functions State Machines:**
   - **`LakehouseCurationStateMachine`:** Triggered hourly (`:15`) by EventBridge to run `BronzeProjector Lambda` → `MERGE order_events` → `MERGE orders` → `Refresh Gold KPIs`.
   - **`LakehouseMaintenanceStateMachine`:** Triggered daily at `02:00 AM ICT` (`19:00 UTC`) to execute buffer pruning → `OPTIMIZE BIN_PACK` → `VACUUM`.

---

## 2. Build, Synthesize & Deploy Commands

```bash
# Validate environment variables and package Lambda artifacts
python3 scripts/validate_env.py
python3 scripts/build_lambdas.py

# Synthesize CloudFormation templates from Python CDK
cdk synth --app "python cdk/app.py" --quiet

# Run CDK template assertions for AnalyticsStack
pytest tests/test_analytics_stack.py -v

# Deploy all stacks to AWS Staging
cdk deploy --all --app "python cdk/app.py"
```

---

## 3. AWS Management Console Verification

Below are live screenshots captured from the deployed AWS `ap-southeast-1` environment:

- **CloudFormation Stacks (`CREATE_COMPLETE` / `UPDATE_COMPLETE`):**
  ![AWS CloudFormation 5 Stacks](/images/5-Workshop/aws-console-cloudformation.png)

- **AWS Step Functions (`LakehouseCurationStateMachine` & `LakehouseMaintenanceStateMachine` — Succeeded):**
  ![AWS Step Functions State Machines](/images/5-Workshop/aws-console-stepfunctions-list.png)
  ![AWS Step Functions Curation Execution Succeeded](/images/5-Workshop/aws-console-stepfunctions.png)

- **Amazon Athena v3 & Apache Iceberg (`orders_masked` — `2.12 KB` scanned across 3,901 orders, multi-shop, `delivery_attempt` 1 & 2, PII masked `K***` / `098*****55`):**
  ![Amazon Athena v3 Query Result](/images/5-Workshop/aws-console-athena-iceberg.png)
