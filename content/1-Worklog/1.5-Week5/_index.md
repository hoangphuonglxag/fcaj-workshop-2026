---
title: "Week 5 Worklog"
date: 2026-11-06
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Master the central role of **Metadata** in Data Lake architectures and understand **AWS Glue Data Catalog** (an Apache Hive Metastore-compatible repository).
* Study **AWS Glue Crawlers**: Automated schema inference, classification algorithms, and dynamic partition discovery on Amazon S3.
* Leverage serverless SQL analytics with **Amazon Athena**: Executing ANSI SQL queries directly on S3 datasets without provisioning infrastructure or loading data into databases.
* Master **Query Optimization & Cost Reduction** strategies: Data Partitioning, columnar file formats (**Apache Parquet, ORC**), and compression algorithms (**Snappy**).
* Explore local analytical querying using **DuckDB** on personal workstations to practice columnar query optimization without cloud costs.

---

### Core Learning Topics & Research Modules This Week:

| Day | Focus Area | Detailed Study Topics & Core Keywords | Recommended Resources & Study Tools |
| :---: | :--- | :--- | :--- |
| **Fri** | **Metadata & AWS Glue Data Catalog** | • **Metadata Fundamentals:** Schema definitions, data types, physical S3 locations, and partition keys.<br>• **Glue Data Catalog Architecture:** Central metadata registry serving as a managed Apache Hive Metastore.<br>• **Catalog Hierarchy:** Database -> Tables -> Partitions. Serving as the shared schema contract across Athena, EMR, and Glue ETL. | • [AWS Glue Data Catalog Concepts](https://docs.aws.amazon.com/glue/latest/dg/components-key-concepts.html#catalog-architecture)<br>• [Hive Metastore vs AWS Glue Catalog](https://aws.amazon.com/blogs/big-data/) |
| **Sat** | **AWS Glue Crawlers & Schema Evolution** | • **Crawler Operations:** Automated jobs traversing designated S3 prefix paths to populate and update catalog tables.<br>• **Classifiers:** Built-in parsing for CSV, JSON, Parquet, Avro, XML, and custom Grok patterns.<br>• **Schema Evolution Handling:** Configuring behavior when new columns or altered types appear. | • [Defining Crawlers in AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html)<br>• Video: Deep Dive into AWS Glue Crawlers |
| **Mon** | **Serverless Querying with Amazon Athena** | • **Athena Architecture:** Interactive serverless query engine powered by distributed Presto / Trino.<br>• **Pricing Mechanics:** Billed at $5 USD per TB of data scanned (data returned is free of charge).<br>• **Workgroups & Query Results:** Configuring mandatory Amazon S3 bucket paths for query result outputs. | • [Amazon Athena User Guide](https://docs.aws.amazon.com/athena/latest/ug/what-is.html)<br>• [SQL Reference for Athena (Trino Engine)](https://docs.aws.amazon.com/athena/latest/ug/ddl-sql-reference.html) |
| **Tue** | **Athena Performance Tuning & Cost Reduction** | • **Storage Format Impact:** Benchmarking uncompressed raw CSVs against columnar Apache Parquet files.<br>• **Partition Pruning:** Filtering with `WHERE year = '2026' AND month = '11'` to restrict S3 file scanning.<br>• **Partition Projection:** Accelerating queries on tables with millions of partitions by bypassing metadata lookup latency. | • [Top 10 Performance Tuning Tips for Athena](https://aws.amazon.com/blogs/big-data/top-10-performance-tuning-tips-for-amazon-athena/)<br>• [Athena Partition Projection Guide](https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html) |
| **Wed** | **Local Query Practice with DuckDB** | • **DuckDB for Analytics:** "The SQLite for Analytics" — an in-process columnar SQL engine running locally via Python/CLI.<br>• **Analytical Practice:** Running direct SQL on local CSV/Parquet files without heavy database servers. | • [DuckDB Documentation](https://duckdb.org/docs/)<br>• Practice: Analyzing local datasets using Python's `duckdb` library |
| **Thu** | **Architecture Design & Synthesis** | • Diagram modern serverless analytics: S3 Data Lake (Parquet partitions) -> Glue Data Catalog -> Amazon Athena -> BI Consumption.<br>• Synthesize cost-efficiency best practices for cloud data engineers working with Athena and S3. | • [Connecting Athena to BI Tools](https://docs.aws.amazon.com/athena/latest/ug/connect-with-jdbc.html) |

---

### Target Outcomes & Competency Checklist:

1. **Catalog Architecture Fluency:** Clearly articulate how S3 storage, Glue Data Catalog schemas, and Athena query engines decouple compute from storage.
2. **Big Data Cost Optimization:** Confidently demonstrate how transitioning from CSV/JSON to Parquet and partitioning saves significant query costs.
3. **Analytical SQL Proficiency:** Master external table DDL (`CREATE EXTERNAL TABLE`), window analytical functions, and partition filtering mechanics.
