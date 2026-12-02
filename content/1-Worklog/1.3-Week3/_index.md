---
title: "Week 3 Worklog"
date: 2026-10-23
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives (19/10/2026 - 23/10/2026 | Status: Completed):

* Master the architecture and capabilities of **Amazon S3 (Simple Storage Service)** — the central foundation of modern cloud Data Lakes.
* Understand **Data Partitioning** strategies and storage cost optimization using **S3 Storage Classes** and **Lifecycle Rules**.
* Compare the three primary cloud storage paradigms: **Block Storage (EBS)**, **File Storage (EFS)**, and **Object Storage (S3)**.
* Study **Amazon RDS (PostgreSQL/MySQL)** as a transactional OLTP data source for analytical ingestion pipelines.
* Master **Amazon DynamoDB** serverless NoSQL modeling (Partition Key, Sort Key, GSI/LSI) for pipeline state management.
* Emulate S3 locally using **MinIO** on Docker.

---

### Weekly Learning & Study Schedule (Mon - Wed - Fri):

| Day | Focus Area | Detailed Study Content & Core Keywords | Recommended Resources & Tools |
| :---: | :--- | :--- | :--- |
| **Mon**<br>(19/10) | **Amazon S3, Data Lake Partitioning & Security** | • **Object Storage & Partitioning:** Object Storage (Key, Value, Metadata, Version ID) vs traditional File Systems; globally unique Bucket naming; Hive-style partitioning (`year=YYYY/month=MM/day=DD/`) cutting Athena/Spark data scans by up to 90%.<br>• **Storage Classes & Lifecycle Rules:** S3 Standard, Intelligent-Tiering, Standard-IA, Glacier tiers; automating Raw data transitions to Glacier after 90 days.<br>• **S3 Security:** Block Public Access, JSON Bucket Policies, `SSE-S3` / `SSE-KMS` encryption, and Versioning. | • [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)<br>• [S3 Storage Classes Comparison](https://aws.amazon.com/s3/storage-classes/)<br>• [S3 Lifecycle Management](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| **Wed**<br>(21/10) | **Storage Comparison, Local MinIO & Amazon RDS** | • **Storage Matrix:** Amazon EBS (single-EC2 Block) vs Amazon EFS (shared NFS) vs Amazon S3 (unlimited HTTP Object API).<br>• **Hands-on Local MinIO:** Spin up **MinIO** via Docker and write Python (`boto3`) scripts to upload, download, and partition objects locally.<br>• **Amazon RDS (Relational Database):** Managed patching & backups; Multi-AZ Deployment (synchronous HA/DR) vs Read Replicas (asynchronous read scaling); extraction strategies (Full Load vs Change Data Capture - CDC). | • [MinIO Docker Quickstart](https://min.io/docs/minio/container/index.html)<br>• [Boto3 S3 Reference](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html)<br>• [Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |
| **Fri**<br>(23/10) | **Amazon DynamoDB & Medallion Data Lakehouse Design** | • **DynamoDB Core Concepts:** Serverless Key-Value / Document NoSQL with single-digit millisecond latency.<br>• **Data Modeling:** Composite Primary Keys (Partition Key + Sort Key), Global Secondary Indexes (GSI), and Local Secondary Indexes (LSI) for fast state and metadata lookups.<br>• **Medallion Architecture:** Design a 3-tier S3 Lakehouse layout (**Bronze / Raw** -> **Silver / Curated** -> **Gold / Aggregated**) and review S3, RDS, and DynamoDB fundamentals. | • [Amazon DynamoDB Core Concepts](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html)<br>• [DynamoDB Local Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html)<br>• [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/) |

---

### Key Outcomes & Competencies Achieved:

1. **Data Lake Storage Mastery:** Explain why S3 is the industry standard for Data Lakes and structure prefixes/partitions for optimal Spark and Athena throughput.
2. **Storage FinOps:** Select appropriate S3 Storage Classes and Lifecycle Policies to reduce storage spend by 70-80%.
3. **Database Architecture Decisions:** Differentiate when to adopt RDS (relational, ACID transactions) versus DynamoDB (NoSQL, sub-10ms key lookups).
