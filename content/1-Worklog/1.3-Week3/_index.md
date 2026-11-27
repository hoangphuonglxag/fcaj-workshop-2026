---
title: "Week 3 Worklog"
date: 2026-10-23
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Master the core features and design patterns of **Amazon S3 (Simple Storage Service)** — the foundational storage layer of modern Cloud Data Lakes.
* Learn **Data Partitioning** strategies and cost optimization with **S3 Storage Classes** and automated **Lifecycle Rules**.
* Compare AWS core storage options: **Block Storage (EBS)**, **File Storage (EFS)**, and **Object Storage (S3)**.
* Understand relational database management via **Amazon RDS (PostgreSQL/MySQL)** — the primary transactional OLTP source for data extraction.
* Learn **Amazon DynamoDB** NoSQL architecture (Partition Keys, Sort Keys) and its role in pipeline checkpointing and state tracking.
* Explore local emulation of S3 using **MinIO** via Docker to test data ingestion workflows locally without a paid AWS account.

---

### Core Learning Topics & Research Modules This Week:

| Day | Focus Area | Detailed Study Topics & Core Keywords | Recommended Resources & Study Tools |
| :---: | :--- | :--- | :--- |
| **Fri** | **Amazon S3 & Data Lake Architecture** | • **Object Storage Mechanics:** Contrast with traditional hierarchical filesystems (Key, Value, Metadata, Version ID).<br>• **Bucket Naming & S3 URI:** Globally unique naming rules and S3 URI syntax (`s3://bucket-name/prefix/`).<br>• **Data Partitioning for Analytics:** Why Data Engineers partition data using `year=YYYY/month=MM/day=DD/` or `country=VN/` (enables partition pruning for Athena/Spark, reducing scan time and query cost by over 90%). | • [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)<br>• [Athena Partitioning Guidelines](https://docs.aws.amazon.com/athena/latest/ug/partitions.html) |
| **Sat** | **S3 Cost Optimization & Security** | • **Storage Tiers:** S3 Standard, S3 Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier Instant Retrieval, Glacier Flexible, and Glacier Deep Archive.<br>• **S3 Lifecycle Rules:** Transitioning raw datasets to Glacier after 90 days and configuring expiration after 365 days.<br>• **S3 Security Posture:** Enabling *Block Public Access*, writing JSON *Bucket Policies*, configuring Server-Side Encryption (*SSE-S3, SSE-KMS*), and enabling *Object Versioning*. | • [S3 Storage Classes Overview](https://aws.amazon.com/s3/storage-classes/)<br>• [S3 Lifecycle Configuration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| **Mon** | **Storage Comparison & Local Emulation** | • **Storage Evaluation Matrix:** Amazon EBS (single-instance block volume) vs Amazon EFS (shared POSIX NFS across multiple instances) vs Amazon S3 (HTTP REST API, unlimited scale).<br>• **Credit-Free Local Emulation:** Running **MinIO** in Docker locally to emulate S3; writing Python `boto3` scripts to upload, download, and organize partitioned folders identical to production AWS S3. | • [MinIO Quickstart with Docker](https://min.io/docs/minio/container/index.html)<br>• [AWS SDK for Python (Boto3) S3 Guide](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html) |
| **Tue** | **Amazon RDS (Relational Databases)** | • **Managed Database Operations:** Automated OS patching, routine backups, and maintenance windows.<br>• **High Availability & Scaling:** Multi-AZ Deployments (synchronous physical standby for failover) vs Read Replicas (asynchronous copies for read scaling).<br>• **Data Engineering Perspective:** Extracting data from OLTP sources (Full load snapshots vs Incremental extraction via Change Data Capture - CDC). | • [Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)<br>• Video: RDS Multi-AZ vs Read Replicas |
| **Wed** | **Amazon DynamoDB (NoSQL Storage)** | • **Serverless NoSQL Architecture:** Key-value and document model, horizontal autoscaling, single-digit millisecond latency at any scale.<br>• **Data Modeling:** Partition Keys (Hash Keys) and Sort Keys (Range Keys) for composite primary keys.<br>• **Secondary Indexes:** Global Secondary Indexes (GSI) and Local Secondary Indexes (LSI).<br>• **Data Engineering Use Cases:** Tracking pipeline checkpoints, ETL run metadata, and fast deduplication caches. | • [DynamoDB Core Components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html)<br>• [DynamoDB Local Testing](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html) |
| **Thu** | **Data Lake Design & Synthesis** | • Diagram a 3-tier Lakehouse storage architecture on S3: **Bronze (Raw Zone)** -> **Silver (Cleansed/Curated Zone)** -> **Gold (Aggregated/Business Zone)**.<br>• Review conceptual practice questions regarding S3 lifecycle policies, RDS Multi-AZ failover, and DynamoDB key design. | • [Medallion Architecture on AWS](https://aws.amazon.com/blogs/big-data/) |

---

### Target Outcomes & Competency Checklist:

1. **Data Lake Storage Mastery:** Deeply comprehend why S3 is the industry standard for Data Lakes; master partition naming conventions for high-performance Spark/Athena querying.
2. **Cost-Reduction Skills:** Know how to pair S3 Storage Classes with Lifecycle Policies to slash enterprise cloud storage expenses by up to 70–80%.
3. **Database Selection Accuracy:** Accurately choose between relational stores (RDS for transactional normalized ACID data) and NoSQL stores (DynamoDB for high-throughput, low-latency key lookups and pipeline state tracking).
