---
title: "Week 7 Worklog"
date: 2026-11-20
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives (16/11/2026 - 20/11/2026 | Status: Completed):

* Master serverless **Batch ETL Processing** using **AWS Glue ETL** and distributed **Apache Spark**.
* Understand **DPU (Data Processing Unit)** sizing and differentiate **AWS Glue DynamicFrames** from **Apache Spark DataFrames**.
* Resolve the **Small Files Problem** on Amazon S3 via `.coalesce()`, `.repartition()`, and implement incremental loads with **Glue Job Bookmarks**.
* Explore **Apache Iceberg** open table format on AWS Glue and practice local **PySpark** scripting.
* Attend **AWS AI Community Day 2026** (Saturday, 21/11/2026) for career insights from CTO Nguyen Hoang Hai and student networking.

---

### Weekly Learning & Activity Schedule (Mon - Wed - Fri):

| Day | Focus Area | Detailed Study Content & Activities | Resources & Outcomes |
| :---: | :--- | :--- | :--- |
| **Mon**<br>(16/11) | **AWS Glue ETL Architecture, DPUs & DynamicFrames** | • **Glue ETL & DPU Sizing:** Serverless Spark execution; 1 DPU = 4 vCPUs + 16 GB RAM; Worker types (`G.1X`, `G.2X`, `G.4X`); per-second DPU-hour billing.<br>• **DataFrame vs DynamicFrame:** Strict schemas versus schema-flexible `DynamicRecord`; built-in transforms (`ResolveChoice`, `DropNullFields`, `ApplyMapping`) and interoperability via `toDF()` / `fromDF()`. | • [AWS Glue ETL Architecture](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl.html)<br>• [Working with DynamicFrames](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-crawler-pyspark-extensions-dynamic-frame.html) |
| **Wed**<br>(18/11) | **Glue Bookmarks, Small Files & AWS AI Community Day** | • **Job Bookmarks & Small Files Mitigation:** State tracking (*Enable / Disable / Pause*) for incremental S3 extraction; consolidating small files via `.coalesce()`, `.repartition()`, and `groupFiles: "inPartition"`.<br>• **AWS AI Community Day 2026 (Saturday, 21/11/2026):** Attended CTO Nguyen Hoang Hai's career trends keynote, networked with delegates from 4 HCMC universities (HCMUTE, UEH, SGU, HUFLIT), and won AWS swag in community trivia. | • [AWS Glue Job Bookmarks](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html)<br>• [Handling Small Files on AWS Glue](https://aws.amazon.com/blogs/big-data/load-data-into-amazon-s3-using-aws-glue-and-mitigate-the-small-file-problem/)<br>• Event 2 Summary Report |
| **Fri**<br>(20/11) | **Local PySpark Lab & Apache Iceberg Lakehouse** | • **Hands-on Local PySpark:** Configure Java JDK & `pip install pyspark`; write a local ETL job initializing `SparkSession`, cleansing raw CSV, computing revenue metrics, and saving partitioned Parquet (`.write.partitionBy("year").parquet(...)`).<br>• **Modern Lakehouse with Apache Iceberg:** Explore ACID transactions, Time Travel, and Schema Evolution on S3; compile a Glue ETL performance checklist. | • [PySpark Getting Started](https://spark.apache.org/docs/latest/api/python/getting_started/index.html)<br>• [Apache Iceberg with AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-format-iceberg.html) |

---

### Key Outcomes & Competencies Achieved:

1. **End-to-End Batch ETL Mastery:** Execute Extract -> Transform -> Load workflows writing partitioned Parquet into Curated Zones.
2. **Big Data Tuning:** Mitigate small-file bottlenecks and implement zero-duplication incremental loading with Glue Job Bookmarks.
3. **PySpark Proficiency:** Author and debug common Spark DataFrame transformations locally.
