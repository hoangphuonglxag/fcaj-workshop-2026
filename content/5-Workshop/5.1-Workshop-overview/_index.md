---
title: "Workshop Overview"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### 1. Introduction to VPC Endpoints and Cloud Network Security

In Amazon Web Services (AWS) architecture, **Amazon S3** is fundamentally a public cloud service whose service endpoints resolve to public IP addresses reachable across the Internet. However, for enterprise data systems handling sensitive customer or financial transactions, transmitting internal traffic over the public Internet poses critical security vulnerabilities and compliance violations.

To eliminate this operational exposure, AWS provides **VPC Endpoints powered by AWS PrivateLink**:
* **VPC Endpoints** are horizontally scaled, redundant, and highly available virtual network components managed by AWS.
* They enable compute workloads (such as Amazon EC2 instances, EKS containers, or AWS Lambda functions) to communicate privately and directly with supported AWS services across the AWS global private network backbone—**without traversing the public Internet**, without requiring public IP assignments, and without depending on Internet Gateways or NAT Gateways.

---

### 2. Comparing the Two VPC Endpoint Architectural Patterns for Amazon S3

AWS provides two distinct endpoint mechanisms designed for different network topologies and deployment scenarios:

| Evaluation Dimension | Gateway VPC Endpoint | Interface VPC Endpoint (AWS PrivateLink) |
|---|---|---|
| **Underlying Mechanism** | Prefix-based route entry inside VPC Route Tables | Dedicated Elastic Network Interface (ENI) with Private IP in Subnet |
| **Resolution Protocol** | AWS Service Prefix List (`pl-xxxx`) | Private DNS name resolution |
| **Connectivity Scope** | Compute resources hosted directly inside the VPC | Resources inside VPC, peered VPCs, and **On-Premises networks** |
| **Pricing Model** | **Completely Free** (Zero hourly or data transfer cost) | Hourly ENI provisioning fee plus per-GB data processing fees |
| **Supported Services** | Amazon S3 and Amazon DynamoDB | Over 100+ AWS services and external partner SaaS |

---

### 3. Hands-on Workshop Architecture Scenario

This workshop guides you through implementing an end-to-end **secure hybrid connectivity model to Amazon S3**, combining both Gateway and Interface endpoints within a simulated enterprise multi-VPC environment:

1. **VPC Cloud (Simulating AWS Cloud Infrastructure):**
   * Hosts cloud-native compute workloads (an EC2 instance residing in a Private Subnet).
   * Configures a **Gateway VPC Endpoint** enabling internal workloads to read and write data to Amazon S3 at high throughput, minimal latency, and zero cost without internet egress.
2. **VPC On-Premise (Simulating Corporate Datacenter / Branch Office):**
   * Emulates a traditional enterprise on-premises facility or manufacturing plant.
   * Runs an EC2 instance configured with **StrongSwan IPsec VPN** connected to **AWS Transit Gateway** to establish an encrypted Site-to-Site VPN tunnel.
   * Provisions an **Interface VPC Endpoint (AWS PrivateLink)** so that on-premises applications can resolve and access Amazon S3 buckets in the cloud using local private IP addresses across the private VPN connection.

![Workshop VPC Endpoint Overview Architecture](/images/5-Workshop/5.1-Workshop-overview/diagram1.png)

---

### 4. Practical Relevance to the GHN Logistics Analytics Platform

The networking and access patterns explored in this workshop provide critical foundational knowledge for enterprise data platforms such as the **GHN Logistics Analytics Platform**:
* **Securing Sensitive Lakehouse Datasets:** S3 buckets hosting logistics waybills and PII records (`raw`, `bronze`, `silver`) are shielded at the network layer, accessible strictly from private subnets via VPC Endpoints.
* **Network Cost Optimization:** Implementing Gateway Endpoints for Amazon S3 and Amazon DynamoDB eliminates recurring NAT Gateway data processing fees ($0.045/GB), saving hundreds of dollars monthly when executing micro-batch pipelines.
* **Data Exfiltration Prevention:** Through **VPC Endpoint Policies**, security administrators can enforce granular restrictions ensuring workloads only communicate with authorized enterprise S3 buckets, preventing data exfiltration to unauthorized personal accounts.
