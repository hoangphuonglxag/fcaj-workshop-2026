---
title: "Week 5 Worklog"
date: 2026-11-06
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives (02/11/2026 - 06/11/2026 | Status: Completed):

* Understand the role of **Metadata** in Data Lake architectures and master **AWS Glue Data Catalog** (Apache Hive Metastore compatible).
* Explore **AWS Glue Crawlers** for automated S3 scanning, schema inference, and partition registration.
* Query S3 datasets interactively using serverless ANSI SQL via **Amazon Athena**.
* Master **Performance & Cost Optimization** techniques: Partitioning, columnar storage (**Apache Parquet / ORC**), and **Snappy** compression.
* Practice local columnar SQL analytics using **DuckDB**.

---

### Weekly Learning & Study Schedule (Mon - Wed - Fri):

| Day | Focus Area | Detailed Study Content & Core Keywords | Recommended Resources & Tools |
| :---: | :--- | :--- | :--- |
| **Mon**<br>(02/11) | **Metadata, AWS Glue Data Catalog & Crawlers** | • **Metadata & Glue Data Catalog:** Centralized metadata layer (`Database -> Tables -> Partitions`) compatible with Hive Metastore and shared across Athena, EMR, Redshift Spectrum, and Glue ETL.<br>• **AWS Glue Crawlers & Schema Evolution:** Scheduled scanning of S3 prefixes; built-in Classifiers (CSV, JSON, Parquet, Avro, Custom Grok); handling additive schema changes automatically. | • [AWS Glue Data Catalog Concepts](https://docs.aws.amazon.com/glue/latest/dg/components-key-concepts.html#catalog-architecture)<br>• [Defining Crawlers in AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html) |
| **Wed**<br>(04/11) | **Amazon Athena Serverless & Query Cost Tuning** | • **Amazon Athena (Trino Engine):** Serverless interactive SQL directly over S3; $5 per TB scanned pricing model; configuring Workgroups and query result buckets.<br>• **Performance Tuning:** Raw CSV vs Snappy-compressed Parquet (90-99% scan reduction); **Partition Pruning** (`WHERE year='2026' AND month='11'`) and **Partition Projection** for high-cardinality tables. | • [Amazon Athena User Guide](https://docs.aws.amazon.com/athena/latest/ug/what-is.html)<br>• [Top 10 Performance Tuning Tips for Athena](https://aws.amazon.com/blogs/big-data/top-10-performance-tuning-tips-for-amazon-athena/)<br>• [Athena Partition Projection](https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html) |
| **Fri**<br>(06/11) | **Local DuckDB Analytics & Data Querying Architecture** | • **Hands-on DuckDB:** Execute analytical SQL directly over local CSV and Parquet datasets via Python/CLI (`SELECT * FROM 'data/*.parquet' WHERE...`).<br>• **Querying Blueprint:** Design the end-to-end flow `S3 Data Lake (Parquet) -> Glue Data Catalog -> Amazon Athena -> BI Tools` and document an Athena FinOps checklist. | • [DuckDB Documentation](https://duckdb.org/docs/)<br>• [Connecting Athena to BI Tools](https://docs.aws.amazon.com/athena/latest/ug/connect-with-jdbc.html) |

---

### Key Outcomes & Competencies Achieved:

1. **Data Catalog Mastery:** Explain how S3 files, Glue Data Catalog definitions, and the Athena query engine interoperate.
2. **Big Data Cost Efficiency:** Articulate why converting JSON/CSV into partitioned Parquet dramatically lowers Athena scan costs.
3. **Analytical SQL Fluency:** Confidently author `CREATE EXTERNAL TABLE` DDLs, window functions, and partition-pruned queries.
