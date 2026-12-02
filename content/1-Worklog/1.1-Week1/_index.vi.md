---
title: "Worklog Tuần 1"
date: 2026-10-09
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1 (05/10/2026 - 09/10/2026 | Trạng thái: Đã hoàn thành):

* Nắm vững các khái niệm nền tảng về **Điện toán đám mây** và **Hạ tầng toàn cầu AWS**.
* Hiểu cơ chế bảo mật và phân quyền với **AWS IAM (Identity & Access Management)** — nền móng để cấp quyền cho các dịch vụ Data sau này.
* Tìm hiểu kiến trúc máy chủ ảo **Amazon EC2** và ổ cứng lưu trữ khối **Amazon EBS**.
* Thiết lập môi trường tự học và giả lập dịch vụ AWS trên máy cá nhân (LocalStack, Docker, AWS CLI) mà không cần thẻ tín dụng / tài khoản AWS trả phí.

---

### Các đề mục kiến thức học & nghiên cứu trong tuần (Lịch học: Thứ 2 - Thứ 4 - Thứ 6):

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung tìm hiểu & Từ khóa cốt lõi | Tài liệu & Môi trường thực hành đề xuất |
| :---: | :--- | :--- | :--- |
| **Thứ 2**<br>(05/10) | **Cloud Fundamentals, AWS Infra & IAM** | • **Khái niệm Cloud:** IaaS vs PaaS vs SaaS; Public vs Private vs Hybrid Cloud.<br>• **AWS Global Infrastructure:** Regions, Availability Zones (AZs), Data Centers, Edge Locations / CloudFront PoPs.<br>• **Mô hình trách nhiệm:** AWS Shared Responsibility Model (Bảo mật CỦA đám mây vs BẢO MẬT TRONG đám mây).<br>• **AWS IAM (Bảo mật & Phân quyền):** Root Account & MFA; IAM Users, Groups, Roles, Policies JSON (Effect, Action, Resource, Condition); khi nào dùng IAM Role thay vì User credential cứng. | • [AWS Global Infrastructure Overview](https://aws.amazon.com/about-aws/global-infrastructure/)<br>• [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)<br>• [AWS IAM Core Concepts](https://docs.aws.amazon.com/iam/latest/UserGuide/introduction.html) |
| **Thứ 4**<br>(07/10) | **Công cụ quản trị, Giả lập Local & Amazon EC2** | • **AWS CLI v2 & LocalStack:** Cài đặt AWS CLI v2, lệnh `aws configure`, quản lý named profiles; tìm hiểu **LocalStack** (giả lập AWS cục bộ qua Docker) và **AWS Educate**.<br>• **Amazon EC2 Architecture:** CPU, vCPU, RAM, Instance Types (T-series General Purpose, C-series Compute, R-series Memory cho Big Data).<br>• **AMI & Bảo mật EC2:** Linux 2023, Ubuntu, Custom AMI; SSH Key Pairs (.pem / .ppk), Security Groups (Inbound / Outbound rules).<br>• **Cơ chế kết nối:** SSH, EC2 Instance Connect, AWS Systems Manager (SSM) Session Manager. | • [Cài đặt AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)<br>• [LocalStack Getting Started](https://docs.localstack.cloud/getting-started/)<br>• [Amazon EC2 Basics](https://docs.aws.amazon.com/ec2/latest/userguide/concepts.html) |
| **Thứ 6**<br>(09/10) | **Amazon EBS (Lưu trữ khối) & Tổng kết Tuần 1** | • **Khái niệm EBS Volume:** Gắn vào 1 EC2 trong cùng 1 AZ (Network Drive), phân biệt Instance Store (mất dữ liệu khi stop) với EBS (bền vững).<br>• **Phân loại Volume:** General Purpose SSD (`gp2`, `gp3`), Provisioned IOPS SSD (`io1`, `io2`), Throughput Optimized HDD (`st1` cho Big Data/Logs).<br>• **EBS Snapshots:** Cơ chế sao lưu gia tăng (Incremental Backup) lưu ngầm định trên S3.<br>• **Ôn tập & Đánh giá:** Hệ thống hóa sơ đồ liên kết `IAM Role -> EC2 -> EBS Volume`, làm bài trắc nghiệm kiến thức Tuần 1 (chuẩn Cloud Practitioner / SAA). | • [Amazon EBS Volume Types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)<br>• [AWS Skill Builder Free Courses](https://explore.skillbuilder.aws/) |

---

### Tiêu chí & Năng lực cần đạt sau tuần 1:

1. **Hiểu rõ bản chất:** Giải thích được vì sao doanh nghiệp chuyển từ On-premise lên Cloud và cách chọn Region tối ưu (độ trễ, chi phí, luật dữ liệu).
2. **Nắm vững IAM:** Viết và đọc hiểu được một JSON IAM Policy cơ bản (ví dụ: cấp quyền chỉ đọc S3 cho một IAM Role).
3. **Hiểu sâu EC2 & EBS:** Phân biệt được sự khác biệt giữa Instance Store và EBS, biết chọn loại EC2 phù hợp khi chạy tác vụ xử lý dữ liệu (RAM-intensive vs CPU-intensive).
