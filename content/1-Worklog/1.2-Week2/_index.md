---
title: "Week 2 Worklog"
date: 2026-10-16
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives (12/10/2026 - 16/10/2026 | Status: Completed):

* Master core AWS networking architecture through **Amazon VPC (Virtual Private Cloud)** — the mandatory security perimeter for deploying data clusters (Redshift, RDS, EMR, Glue).
* Plan IPv4 **CIDR** address spaces and partition networks into **Public Subnets** and **Private Subnets**.
* Understand packet routing flows via **Internet Gateways (IGW)**, **Route Tables**, and **NAT Gateways**.
* Compare two foundational network firewalls: **Security Groups (Stateful)** and **Network Access Control Lists - NACLs (Stateless)**.
* Study **VPC Endpoints (Gateway Endpoint for Amazon S3)** — a vital pattern enabling private, zero-cost, high-bandwidth access to S3 across AWS's internal backbone.

---

### Weekly Learning & Study Schedule (Mon - Wed - Fri):

| Day | Focus Area | Detailed Study Content & Core Keywords | Recommended Resources & Tools |
| :---: | :--- | :--- | :--- |
| **Mon**<br>(12/10) | **Amazon VPC, CIDR, Subnets & Internet Gateway** | • **VPC & CIDR Planning:** Logically isolated virtual network; IPv4 subnetting (`10.0.0.0/16` = 65,536 IPs, `/24` = 256 IPs); 5 AWS reserved IP addresses per subnet.<br>• **Public vs Private Subnets:** Distinguishing via Auto-assign Public IP and default routes pointing to an Internet Gateway.<br>• **Routing & Multi-AZ:** Internet Gateway (IGW), Local Route and Default Route (`0.0.0.0/0` -> `igw-xxxx`); why production architectures span at least 2 Availability Zones. | • [AWS VPC Fundamentals](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)<br>• [Visual Subnet Calculator](https://www.davidc.net/sites/default/subnets/subnets.html)<br>• [VPC Route Tables Guide](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) |
| **Wed**<br>(14/10) | **NAT Gateway & Network Firewalls (SG vs NACLs)** | • **NAT Gateway & Private Egress:** Enabling Private Subnet workers (EC2, Spark) to download packages (`pip`, `yum`, `maven`) without exposing inbound internet access; comparing NAT Gateway vs NAT Instance and Elastic IP (EIP).<br>• **Security Groups (SG):** Instance-level **Stateful** firewall (return traffic allowed automatically).<br>• **NACLs:** Subnet-level **Stateless** firewall evaluated in numbered rule order.<br>• **Bastion Host:** Controlled secure administrative access to Private Subnet workloads. | • [AWS NAT Gateway Docs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)<br>• [Security Groups vs NACLs Comparison](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Security.html) |
| **Fri**<br>(16/10) | **VPC Endpoints, Data Pipeline Optimization & Architecture Diagram** | • **Data Engineering Cost Trap:** NAT Gateway data processing charges (~$0.045/GB) escalate rapidly when Private Subnet Spark jobs read terabytes from S3.<br>• **VPC Endpoints (AWS PrivateLink):**<br>&emsp; + **Gateway Endpoint:** For Amazon S3 and DynamoDB (zero cost, route-table managed).<br>&emsp; + **Interface Endpoint:** For other AWS services (provisions an ENI with Private IP).<br>• **Architecture Design:** Draw an end-to-end Multi-AZ Data Platform VPC diagram in draw.io and review SAA networking scenario questions. | • [VPC Endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)<br>• [AWS PrivateLink Architecture](https://aws.amazon.com/privatelink/)<br>• [draw.io AWS Icons](https://app.diagrams.net/) |

---

### Key Outcomes & Competencies Achieved:

1. **Network Architecture Design:** Independently design and explain a production VPC diagram specifying Load Balancer, Data Processing Worker, and Database placement.
2. **Packet Flow Clarity:** Trace outbound package installation traffic from a Private Subnet instance through a NAT Gateway to PyPI.
3. **Data Cost Optimization:** Articulate why **S3 Gateway Endpoints** are a mandatory best practice for VPC-hosted AWS data architectures.
