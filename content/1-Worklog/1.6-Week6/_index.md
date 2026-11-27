---
title: "Week 6 Worklog"
date: 2026-11-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Explore real-time streaming data ingestion concepts using the **Amazon Kinesis** ecosystem.
* Differentiate between **Kinesis Data Streams (KDS)** (customizable low-latency sharded streams) and **Kinesis Data Firehose (KDF)** (managed serverless delivery to S3/Redshift).
* Workshop Team Alignment: Approved the **GHN Logistics Analytics Platform Proposal**, reviewed architecture specifications, and took ownership of **Member 2 (Serving & State Machine Engineer)**.
* Attended the **AWS AI Community Day** event: Networked with IT students from HUFLIT and engaged with the broader AWS developer community.

---

### Tasks Completed This Week:

| Day | Focus Area | Task Scope & Execution Plan | Key Deliverable |
| :---: | :--- | :--- | :--- |
| **Fri** | **Team Meeting & Proposal Alignment** | • Convened team meeting: Approved **GHN Logistics Analytics Platform** proposal.<br>• Reviewed 5 independent domains: Formally assigned role of **Member 2 (Serving & State Machine)**.<br>• Studied Architecture v5.0 and data contract specifications. | • Team responsibility matrix and `docs/TEAM_TIMELINE.md`. |
| **Sat** | **Introduction to Amazon Kinesis** | • **Streaming Fundamentals:** High-velocity, continuous data streams (IoT, clickstreams, logs).<br>• **Kinesis Data Streams (KDS):** Shard capacity mechanics, On-demand vs Provisioned modes.<br>• **Kinesis Data Firehose (KDF):** Serverless loading, automated format conversion (JSON to Parquet) into S3. | • Technical notes comparing KDS vs KDF. |
| **Mon** | **Member 2 Module: Data Modeling** | • Defined DynamoDB Orders table schema: Primary key `pk=ORDER#{code}`, `sk={created_date}`, terminal flag `is_terminal`, and attempt counter `delivery_attempt`.<br>• Implemented `src/lambda/processor/transformer.py`: Classified 7 terminal states, cast numbers to `Decimal`. | • Completed `transformer.py` codebase. |
| **Tue** | **State Machine & Conditional Writes** | • Implemented DynamoDB `ConditionExpression` in `ddb_writer.py` comparing `phase_rank` and `delivery_attempt`.<br>• Permitted retry loops (e.g., attempt 2 `delivering` successfully supersedes attempt 1 `delivery_fail`). | • `ddb_writer.py` implementation with two-level state machine. |
| **Wed** | **AWS AI Community Day Attendance** | • Participated in **AWS AI Community Day**: Explored keynote sessions covering Generative AI and modern cloud architectures.<br>• Networked with fellow software engineering students from **HUFLIT**.<br>• Won official community swag (an AWS insulated water bottle and canvas tote bag). | • Broadened industry connections and compiled event takeaways. |
| **Thu** | **Weekly Synthesis & Review** | • Verified milestone progress: Successfully closed data modeling and foundational streaming knowledge.<br>• Prepared for advanced distributed processing modules. | • Completed Week 6 technical notes. |

---

### Key Competencies Achieved:

1. **Streaming Ingestion Fundamentals:** Clear understanding of when to leverage Amazon Kinesis and contrasting KDS vs KDF in real-time pipelines.
2. **Contract-Driven Teamwork:** Smooth collaboration with Tech Lead using decoupled mock contracts, kicking off Member 2 on schedule.
3. **Active Community Engagement:** Networked with peers from HUFLIT and gathered practical industry insights on cloud AI trends.
