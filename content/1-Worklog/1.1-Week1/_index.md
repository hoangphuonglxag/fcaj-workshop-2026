---
title: "Week 1 Worklog"
date: 2026-10-09
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives (05/10/2026 - 09/10/2026 | Status: Completed):

* Master foundational concepts of **Cloud Computing** and **AWS Global Infrastructure**.
* Understand security and access governance via **AWS IAM (Identity & Access Management)** — the foundation for data service authorization.
* Explore virtual compute architecture (**Amazon EC2**) and persistent block storage (**Amazon EBS**).
* Set up a self-study and local AWS emulation environment (LocalStack, Docker, AWS CLI) without requiring a credit card or paid AWS account.

---

### Weekly Learning & Study Schedule (Mon - Wed - Fri):

| Day | Focus Area | Detailed Study Content & Core Keywords | Recommended Resources & Labs |
| :---: | :--- | :--- | :--- |
| **Mon**<br>(05/10) | **Cloud Fundamentals, AWS Infra & IAM** | • **Cloud Paradigms:** IaaS vs PaaS vs SaaS; Public vs Private vs Hybrid Cloud.<br>• **AWS Global Infrastructure:** Regions, Availability Zones (AZs), Data Centers, Edge Locations / CloudFront PoPs.<br>• **Responsibility Model:** AWS Shared Responsibility Model (Security OF the Cloud vs Security IN the Cloud).<br>• **AWS IAM (Security & Permissions):** Root Account protection & MFA; IAM Users, Groups, Roles, Policies JSON (Effect, Action, Resource, Condition); when to use IAM Roles instead of hardcoded credentials. | • [AWS Global Infrastructure Overview](https://aws.amazon.com/about-aws/global-infrastructure/)<br>• [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)<br>• [AWS IAM Core Concepts](https://docs.aws.amazon.com/iam/latest/UserGuide/introduction.html) |
| **Wed**<br>(07/10) | **Management Tools, Local Emulation & Amazon EC2** | • **AWS CLI v2 & LocalStack:** Installation, `aws configure`, managing named profiles; exploring **LocalStack** (AWS local cloud emulator via Docker) and **AWS Educate**.<br>• **EC2 Architecture:** vCPU, RAM, Instance families (T-series General Purpose, C-series Compute, R-series Memory for Big Data).<br>• **AMI & EC2 Security:** Linux 2023, Ubuntu, Custom AMI; SSH Key Pairs (.pem / .ppk), Security Groups (Stateful firewall rules).<br>• **Connection Mechanics:** SSH, EC2 Instance Connect, AWS Systems Manager (SSM) Session Manager. | • [AWS CLI Installation Guide](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)<br>• [LocalStack Documentation](https://docs.localstack.cloud/getting-started/)<br>• [Amazon EC2 Basics](https://docs.aws.amazon.com/ec2/latest/userguide/concepts.html) |
| **Fri**<br>(09/10) | **Amazon EBS (Block Storage) & Week 1 Synthesis** | • **EBS Volume Concepts:** Network-attached storage within a single AZ; distinguishing ephemeral Instance Store from persistent EBS.<br>• **Volume Types:** General Purpose SSD (`gp2`, `gp3`), Provisioned IOPS SSD (`io1`, `io2`), Throughput Optimized HDD (`st1` for large streaming/batch logs).<br>• **EBS Snapshots:** Incremental backup mechanism backed by Amazon S3.<br>• **Review & Self-Assessment:** Map the end-to-end linkage `IAM Role -> EC2 -> EBS Volume` and complete Cloud Practitioner / SAA practice questions. | • [Amazon EBS Volume Types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)<br>• [AWS Skill Builder Free Learning](https://explore.skillbuilder.aws/) |

---

### Key Outcomes & Competencies Achieved:

1. **Cloud Fundamentals:** Clearly articulate why enterprises migrate from On-Premises to Cloud and how to select optimal Regions (latency, cost, compliance).
2. **IAM Proficiency:** Author and audit JSON IAM Policies (e.g., granting read-only S3 access to an IAM Role).
3. **EC2 & EBS Mastery:** Distinguish Instance Store from EBS and select appropriate EC2 instance families for data workloads (RAM-intensive vs CPU-intensive).
