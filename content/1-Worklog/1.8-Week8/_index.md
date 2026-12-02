---
title: "Week 8 Worklog"
date: 2026-11-27
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives (23/11/2026 - 27/11/2026 | Status: Completed):

* Master **Cloud Data Warehousing** with **Amazon Redshift** and **Amazon Redshift Serverless**.
* Understand **Massively Parallel Processing (MPP)** and **Columnar Storage** architectures.
* Design analytical data models: **Star Schema**, **Snowflake Schema**, **Distribution Styles**, and **Sort Keys**.
* Practice local Star Schema modeling in **PostgreSQL** alongside parallel **`COPY`** and **Redshift Spectrum**.
* Finalize and deploy mid-term internship report deliverables (GHN Proposal, architecture diagram, 3 Blogs, 2 Events, Feedback) to GitHub Pages.

---

### Weekly Learning & Project Schedule (Mon - Wed - Fri):

| Day | Focus Area | Detailed Study Content & Tasks | Resources & Deliverables |
| :---: | :--- | :--- | :--- |
| **Mon**<br>(23/11) | **Amazon Redshift MPP Architecture & Dimensional Modeling** | • **OLAP vs OLTP & MPP:** Leader Node vs Compute Nodes (**Slices**); dynamic RPU scaling in **Redshift Serverless**.<br>• **Dimensional Data Modeling:** Fact vs Dimension tables; why **Star Schema** outperforms Snowflake Schema on Redshift; **SCD Type 1 & Type 2**. | • [Amazon Redshift Developer Guide](https://docs.aws.amazon.com/redshift/latest/dg/welcome.html)<br>• [Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) |
| **Wed**<br>(25/11) | **Redshift Table Tuning: Distribution Styles, Sort Keys & Zone Maps** | • **Distribution Styles (Preventing Skew):** Evaluating **AUTO**, **EVEN**, **KEY**, and **ALL**.<br>• **Sort Keys & Zone Maps:** 1 MB block MIN/MAX metadata skipping irrelevant disk I/O; **Compound** vs **Interleaved Sort Keys**.<br>• **Report Updates:** Drafted event takeaways (**4-EventParticipated**) and synchronized all 3 technical blogs (**3-BlogsPosted**). | • [Choosing a Distribution Style](https://docs.aws.amazon.com/redshift/latest/dg/t_Distributing_data.html)<br>• [Choosing Sort Keys on Redshift](https://docs.aws.amazon.com/redshift/latest/dg/t_Sorting_data.html) |
| **Fri**<br>(27/11) | **Bulk COPY, Redshift Spectrum & Hugo Report Deployment** | • **Bulk Loading & Local PostgreSQL:** Studied parallel S3 **`COPY`** and **Redshift Spectrum**; ran PostgreSQL locally to build a Star Schema (`dim_customer`, `dim_product`, `dim_date`, `fact_orders`).<br>• **Report Deployment (27/11):** Authored and embedded `architechture_proposal.png` for the **GHN Logistics Analytics Platform**, finalized **2-Proposal**, **4-EventParticipated** (with Bitexco Watch Party & Community Day photos), **5.1-Workshop-overview**, **6-Self-evaluation**, **7-Feedback**, fixed Hugo v0.134 CI compatibility, and pushed to GitHub Pages. | • [Using COPY in Redshift](https://docs.aws.amazon.com/redshift/latest/dg/r_COPY.html)<br>• Live report website deployed on GitHub Pages (commit `e40c81a`) |

---

### Key Outcomes & Competencies Achieved:

1. **Dimensional Modeling & Tuning:** Design Star Schemas and optimize Redshift `DISTSTYLE` and `SORTKEY` choices.
2. **Verified Bilingual Report Portal:** Published verified Proposal, Blogs, Events, and Workshop documentation cleanly via GitHub Actions.
