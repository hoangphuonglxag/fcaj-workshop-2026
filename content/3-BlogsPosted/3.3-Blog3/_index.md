---
title: "AWS Glue Bookmarks - Incremental Data Processing with Zero Extra Cost"
date: 2026-11-03
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---


* **Author:** HelloWorld Group
* **Publication Date:** 03/11/2026
* **Community Forum:** [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2325017111596581/)

---

## 1. The Challenge of Scheduled Batch ETL

In production cloud Data Lakes built on Amazon S3, new records continuously land via real-time streams or periodic batch drops.

A recurring dilemma confronting data engineers when scheduling nightly Glue ETL runs is:
* **How can a Glue Job process only newly arrived files without reprocessing the entire historical dataset?**
* Without an automated state-tracking mechanism, jobs default to full table scans.

### The Consequences of Missing Incremental Extraction:
1. **Compounding DPU Billing Waste:** As data accumulates over months, job runtimes grow linearly, driving computational DPU expenses to unsustainable levels.
2. **Data Duplication Hazards:** Reprocessing historical files causes duplicate inserts in downstream storage targets lacking robust upsert mechanisms.
3. **Application Complexity:** Engineers often attempt manual tracking workarounds (storing timestamps in DynamoDB or maintaining complex date prefix directories), introducing unnecessary maintenance friction.

AWS Glue elegantly resolves this challenge at zero operational cost via **Job Bookmarks**.

---

## 2. How AWS Glue Job Bookmarks Work

**AWS Glue Job Bookmarks** is a native state-persistence mechanism that tracks processed data states across successive ETL executions.

### Mechanical Principles:
* **Amazon S3 Sources:** When Bookmarks are enabled, Glue records object metadata (last modified timestamps, version IDs, partition folder paths) from the prior run. During the subsequent execution, Glue automatically skips historical objects and dispatches strictly new files to the Apache Spark cluster.
* **Relational JDBC Sources:** Bookmarks track monotonically increasing primary keys or timestamp update columns (`updated_at`) to delineate the incremental boundary.

---

## 3. The Three Configuration States

When authoring a Glue Job, engineers can specify one of three Bookmark modes:

1. **Enable (Recommended for Production):**
   * Automatically persists and advances state upon successful job completion.
   * Ensures strictly incremental ingestion, eliminating duplicate records.
2. **Disable:**
   * Ignores historical checkpoints and executes a full source scan.
   * Ideal for one-off full historical reloads or Data Lake reorganizations.
3. **Pause:**
   * Freezes the checkpoint at the last successful execution timestamp.
   * Repeated executions process only records landing after the frozen checkpoint. Invaluable during testing and debugging cycles without disturbing production watermarks.

---

## 4. Operational and Economic Benefits

* **Drastic Runtime Compression:** Instead of taking hours to reread hundreds of gigabytes, jobs complete within minutes by isolating the day's incremental files.
* **Significant DPU Cost Savings:** Glue compute billing maps directly to execution duration. Shortening runtimes cuts operational ETL costs by 70% to 90%.
* **Zero Additional Licensing:** Job Bookmarks are a built-in feature of AWS Glue provided **completely free of charge**.

---

## 5. Key Engineering Considerations

To prevent runtime anomalies, data engineers should follow these best practices:
1. **Immutable Data Patterns:** Job Bookmarks track new additions. If existing files are overwritten in-place with identical names and sizes in rapid succession, detection can be ambiguous. Adhering to immutable object patterns (unique timestamped filenames) ensures flawless tracking.
2. **Historical Backfilling and Rewinding:** When business transformation logic changes and historical datasets must be reprocessed, the bookmark can be reset via the AWS CLI:
   ```bash
   aws glue reset-job-bookmark --job-name my-daily-etl-job
   ```
3. **Supported Formats:** Job Bookmarks operate with peak reliability on standard columnar and structured formats including JSON, CSV, Apache Parquet, Apache ORC, and Avro.

---

## 6. Conclusion

AWS Glue Job Bookmarks deliver immense architectural and economic value. By automating state tracking and enabling seamless incremental processing, data engineers can scale enterprise Data Lakes reliably while keeping cloud operational budgets firmly under control.
