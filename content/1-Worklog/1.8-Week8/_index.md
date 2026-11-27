---
title: "Week 8 Worklog"
date: 2026-11-27
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Master **Cloud Data Warehousing** architectures using **Amazon Redshift** and **Amazon Redshift Serverless**.
* Understand **Massively Parallel Processing (MPP)** compute topology and columnar physical storage engines.
* Learn dimensional data modeling: **Star Schemas** vs **Snowflake Schemas** with Fact and Dimension tables.
* Master Redshift performance tuning via **Distribution Styles (AUTO, EVEN, KEY, ALL)** and **Sort Keys (Compound, Interleaved)**.
* Learn high-throughput bulk ingestion via the **`COPY` command from Amazon S3** and federated lake querying with **Redshift Spectrum**.
* Practice dimensional modeling and analytical SQL locally using **PostgreSQL** without cloud billing.

---

### Core Learning Topics & Research Modules This Week:

| Day | Focus Area | Detailed Study Topics & Core Keywords | Recommended Resources & Study Tools |
| :---: | :--- | :--- | :--- |
| **Fri** | **Amazon Redshift Architecture & MPP** | • **OLAP vs OLTP Paradigms:** Distinct workloads between analytical reporting (read-heavy, complex scans) and transactional engines (row-oriented, concurrent writes).<br>• **MPP Compute Grid:** Horizontally distributed query execution across dedicated cluster nodes.<br>• **Leader Node vs Compute Slices:** The Leader node parses queries, compiles C++ execution plans, and dispatches tasks to Compute Node **Slices**.<br>• **Redshift Serverless:** Automated provisioning and dynamic scaling metered in Redshift Processing Units (RPUs). | • [Amazon Redshift Database Developer Guide](https://docs.aws.amazon.com/redshift/latest/dg/welcome.html)<br>• [Redshift Architecture Overview](https://docs.aws.amazon.com/redshift/latest/dg/c_high_level_system_architecture.html) |
| **Sat** | **Dimensional Data Modeling** | • **Fact Tables:** Storing quantitative transactional measurements (revenue, quantities, duration).<br>• **Dimension Tables:** Contextual descriptive entities (customers, products, geographies, dates).<br>• **Star vs Snowflake Schemas:** Star schemas favor denormalization for faster joins, making them the preferred model for Redshift.<br>• **Slowly Changing Dimensions (SCD):** Implementing SCD Type 1 (overwrite) vs SCD Type 2 (historical versioning with effective date ranges). | • [Kimball Group Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/)<br>• [Star Schema Design on Redshift](https://docs.aws.amazon.com/redshift/latest/dg/c_designing-tables-best-practices.html) |
| **Mon** | **Table Distribution Styles** | • **Data Skew Bottleneck:** Unbalanced row distribution overloading specific compute slices while others sit idle.<br>• **4 Distribution Styles:**<br>&emsp; + **AUTO:** Managed automated allocation (starts as ALL, transitions to EVEN as tables expand).<br>&emsp; + **EVEN:** Round-robin slice distribution (ideal for tables with no clear join keys).<br>&emsp; + **KEY:** Matching hash values co-located on identical slices (eliminates network shuffle during joins).<br>&emsp; + **ALL:** Full table replicated to all nodes (best for small dimensions under 3-5M rows). | • [Choosing a Distribution Style](https://docs.aws.amazon.com/redshift/latest/dg/t_Distributing_data.html)<br>• Video: Deep Dive into Redshift Distribution & Sort Keys |
| **Tue** | **Sort Keys & Zone Maps Optimization** | • **Zone Maps Architecture:** Metadata maintaining MIN and MAX values for every 1 MB disk block.<br>• **I/O Elimination:** Queries filtering with `WHERE sale_date = '2026-11-02'` skip scanning millions of non-qualifying disk blocks.<br>• **Compound vs Interleaved Sort Keys:** Compound keys favor queries following prefix column order; Interleaved keys treat every designated column with equal weighting. | • [Choosing Sort Keys on Redshift](https://docs.aws.amazon.com/redshift/latest/dg/t_Sorting_data.html)<br>• [Table Design Best Practices Guide](https://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-tables.html) |
| **Wed** | **High-Throughput Loading & Spectrum** | • **Why Multi-row INSERTs are Forbidden:** `INSERT` statements pass serially through the Leader node.<br>• **The `COPY` Command:** Parallelized bulk data loading directly from S3 partitions into all Redshift slices simultaneously.<br>• **Redshift Spectrum:** Querying exabytes of Parquet files residing on S3 directly using standard SQL without disk ingestion. | • [Using the COPY Command in Redshift](https://docs.aws.amazon.com/redshift/latest/dg/r_COPY.html)<br>• [Amazon Redshift Spectrum Getting Started](https://docs.aws.amazon.com/redshift/latest/dg/c-getting-started-using-spectrum.html) |
| **Thu** | **Local Modeling Practice & Synthesis** | • Run **PostgreSQL** locally (or via Docker) as a local SQL modeling workbench.<br>• Author SQL DDL scripts creating `dim_customer`, `dim_product`, `dim_date`, and `fact_orders`.<br>• Load sample datasets and write analytical SQL aggregations using `ROW_NUMBER()`, `DENSE_RANK()`, and windowed metrics. | • [PostgreSQL Official Documentation](https://www.postgresql.org/docs/)<br>• Practice: Dimensional modeling scripts and analytical queries |

---

### Target Outcomes & Competency Checklist:

1. **Data Warehouse Modeling Fluency:** Design optimal Star Schemas for business domain problems.
2. **Redshift Performance Engineering:** Correctly apply DISTSTYLE and SORTKEY configurations to eliminate network shuffle and disk scanning overhead.
3. **Hybrid Ingestion Competency:** Master parallel data loading using `COPY` and federated Lakehouse queries via Redshift Spectrum.
