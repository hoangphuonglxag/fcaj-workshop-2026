---
title: "Week 6 Worklog"
date: 2026-11-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives (09/11/2026 - 13/11/2026 | Status: Completed):

* Understand **Real-Time Streaming Data Ingestion** concepts and the **Amazon Kinesis** ecosystem.
* Distinguish architectural use cases between **Amazon Kinesis Data Streams (KDS)** and **Amazon Data Firehose (KDF)**.
* Master core streaming mechanics: **Shards, Partition Keys, Sequence Numbers, Buffering Hints**, and retention windows.
* Compare AWS event ingestion patterns (**Amazon SQS FIFO vs Amazon Kinesis**) to make sound architectural trade-offs.

---

### Weekly Learning & Study Schedule (Mon - Wed - Fri):

| Day | Focus Area | Detailed Study Content & Core Keywords | Recommended Resources & Tools |
| :---: | :--- | :--- | :--- |
| **Mon**<br>(09/11) | **Streaming Fundamentals & Amazon Kinesis Data Streams (KDS)** | • **Streaming vs Batch:** Handling continuous real-time event feeds (IoT telemetry, clickstreams, application logs, order events).<br>• **KDS Architecture:** **Shards** (1 MB/s or 1,000 records/sec write; 2 MB/s read per shard); using **Partition Keys** to prevent hot shards; **On-Demand** vs **Provisioned** capacity modes; retention from 24 hours up to 365 days. | • [Amazon Kinesis Data Streams Guide](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)<br>• [KDS Capacity Modes](https://docs.aws.amazon.com/streams/latest/dev/how-do-i-size-a-stream.html) |
| **Wed**<br>(11/11) | **Amazon Data Firehose (KDF) & Near Real-Time Delivery** | • **Firehose Overview:** Fully managed serverless delivery stream (near real-time, minimum 60-second buffer) requiring zero shard management.<br>• **Key Capabilities:** Configuring **Buffer Size** and **Buffer Interval**; inline AWS Lambda transformations; automatic JSON-to-**Parquet/ORC** format conversion via AWS Glue Data Catalog before writing directly to Amazon S3 or Redshift. | • [Amazon Data Firehose Developer Guide](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html)<br>• [Record Format Conversion in Firehose](https://docs.aws.amazon.com/firehose/latest/dev/record-format-conversion.html) |
| **Fri**<br>(13/11) | **Ingestion Decision Matrix (SQS FIFO vs Kinesis) & Week 6 Review** | • **Architectural Comparison:** Evaluating **Amazon SQS FIFO** (strict per-`MessageGroupId` ordering and decoupled point-to-point processing) versus **Kinesis Data Streams** (fan-out to multiple independent consumers with replay) and **Data Firehose** (direct S3 Data Lake delivery).<br>• **Synthesis:** Consolidate AWS streaming reference diagrams and prepare for distributed Spark and Glue ETL in Week 7. | • [Choosing AWS Messaging Services](https://aws.amazon.com/blogs/compute/choosing-between-messaging-services-for-serverless-applications/)<br>• Personal KDS vs KDF vs SQS FIFO comparison notes |

---

### Key Outcomes & Competencies Achieved:

1. **Streaming Ingestion Fundamentals:** Understand shards, partition keys, throughput sizing, and buffering trade-offs in Amazon Kinesis.
2. **KDS vs KDF Clarity:** Identify when custom millisecond consumers require KDS versus when serverless S3 delivery fits Firehose.
3. **Messaging Pattern Selection:** Confidently select between SQS FIFO and Kinesis based on ordering, replay, and cost requirements.
