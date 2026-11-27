---
title: "Week 7 Worklog"
date: 2026-11-20
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Master serverless **Batch ETL Processing** architectures using **AWS Glue ETL**.
* Understand how AWS Glue abstracts and manages **Apache Spark** via **DPUs (Data Processing Units)**.
* Contrast the AWS-native **DynamicFrame** construct with the standard **Apache Spark DataFrame**.
* Overcome the classic Big Data challenge: **Small Files Problem** on Amazon S3 using `.coalesce()` and `.repartition()`.
* Learn incremental pipeline processing using **AWS Glue Job Bookmarks**.
* Explore modern Lakehouse open table standards: **Apache Iceberg** integration with AWS Glue.
* Set up a local **PySpark** environment on a personal machine to write and debug ETL jobs without cloud infrastructure expenses.

---

### Core Learning Topics & Research Modules This Week:

| Day | Focus Area | Detailed Study Topics & Core Keywords | Recommended Resources & Study Tools |
| :---: | :--- | :--- | :--- |
| **Fri** | **AWS Glue ETL & DPU Mechanics** | • **Serverless Spark Runtime:** Fully managed Spark execution with automated warmup and autoscaling.<br>• **DPU (Data Processing Unit):** Compute sizing abstraction where 1 DPU = 4 vCPUs and 16 GB memory.<br>• **Worker Types:** G.1X (1 DPU), G.2X (2 DPUs for memory-intensive/ML workloads), G.4X / G.8X, Standard (legacy).<br>• **Billing Model:** Charged per DPU-hour billed down to the exact second. | • [AWS Glue ETL Architecture](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl.html)<br>• [AWS Glue Worker Types Guide](https://docs.aws.amazon.com/glue/latest/dg/add-job.html#worker-types) |
| **Sat** | **Spark DataFrames vs Glue DynamicFrames** | • **Spark DataFrame:** Requires strict, predefined schema contracts; crashes when encountering schema anomalies.<br>• **Glue DynamicFrame:** Schema-flexible construct handling ambiguous types (DynamicRecord).<br>• **Native Transforms:** `ResolveChoice` (resolving divergent data types), `DropNullFields`, `ApplyMapping` (declarative type casting and column renaming). | • [Working with DynamicFrames](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-crawler-pyspark-extensions-dynamic-frame.html)<br>• Interoperability: `toDF()` and `fromDF()` methods |
| **Mon** | **Incremental Loading with Job Bookmarks** | • **Job Bookmarks Explained:** State-tracking mechanism enabling Glue to remember S3 files processed in prior executions.<br>• **Configuration States:** *Enable* (processes only newly uploaded files), *Disable* (re-reads entire directory), *Pause* (freezes bookmark state).<br>• **Practical Value:** Constructing daily incremental batch loaders without duplicate ingestion or manual tracking tables. | • [Tracking Processed Data with Bookmarks](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html)<br>• Requirements for bookmark tracking on S3 object keys |
| **Tue** | **Small Files Problem & Partition Sizing** | • **The Small Files Challenge:** Ingestion generating thousands of tiny kilobyte-sized files on S3, causing severe I/O degradation during Spark and Athena reads.<br>• **Remediation Techniques:**<br>&emsp; + Using `.coalesce(n)` or `.repartition(n)` prior to writing.<br>&emsp; + Applying `groupFiles: "inPartition"` in Glue to merge small files into optimal reader partitions.<br>• **Writing Curated Data:** Exporting Snappy-compressed Parquet with logical partition columns. | • [Mitigating Small Files on AWS Glue](https://aws.amazon.com/blogs/big-data/load-data-into-amazon-s3-using-aws-glue-and-mitigate-the-small-file-problem/)<br>• [Spark Coalesce vs Repartition Deep Dive](https://spark.apache.org/docs/latest/api/python/) |
| **Wed** | **Local PySpark Practice (No Cloud Account)** | • **Local Setup:** Installing Java JDK 11/17 and PySpark via `pip install pyspark`.<br>• **Hands-on Scripting:**<br>&emsp; + Initializing `SparkSession.builder.appName("LocalETL").getOrCreate()`.<br>&emsp; + Reading raw CSV, dropping null records, formatting timestamps, and computing aggregations.<br>&emsp; + Writing partitioned output to local disk: `.write.partitionBy("year").parquet(...)`. | • [PySpark Getting Started](https://spark.apache.org/docs/latest/api/python/getting_started/index.html)<br>• Hands-on: Building an end-to-end local PySpark ETL script |
| **Thu** | **Modern Lakehouse: Apache Iceberg & Synthesis** | • **Apache Iceberg Overview:** High-performance open table format enabling database ACID guarantees, time-travel audits, and in-place schema evolution on S3.<br>• **AWS Integration:** Native Iceberg read/write support across Glue, Athena, and EMR.<br>• Synthesize best practices for optimizing AWS Glue ETL runtimes and memory allocations. | • [Using Apache Iceberg with AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-format-iceberg.html) |

---

### Target Outcomes & Competency Checklist:

1. **ETL Pipeline Fluency:** Master the sequential progression: Extract (from S3/Databases) -> Transform (cleaning, casting, aggregations) -> Load (partitioned Parquet into Curated Zone).
2. **Big Data Problem Solving:** Understand the performance penalties of small files and know how to calibrate output file counts.
3. **PySpark Coding Skills:** Confidently write idiomatic PySpark code for scalable data transformation.
