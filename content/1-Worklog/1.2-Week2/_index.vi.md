---
title: "Worklog Tuần 2"
date: 2026-10-16
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2 (12/10/2026 - 16/10/2026 | Trạng thái: Đã hoàn thành):

* Nắm vững kiến trúc mạng cốt lõi của AWS qua **Amazon VPC (Virtual Private Cloud)** — ranh giới bảo mật bắt buộc để triển khai các cụm dữ liệu (Redshift, RDS, EMR, Glue).
* Hiểu cách quy hoạch dải mạng **CIDR**, phân chia **Public Subnet** và **Private Subnet**.
* Làm rõ luồng điều hướng gói tin với **Internet Gateway (IGW)**, **Route Tables**, và **NAT Gateway**.
* So sánh sâu hai cơ chế tường lửa: **Security Groups (Stateful)** và **Network Access Control Lists - NACLs (Stateless)**.
* Nghiên cứu cơ chế **VPC Endpoints (Gateway Endpoint cho Amazon S3)** — kiến trúc sống còn giúp các tác vụ Data truy cập S3 qua mạng nội bộ của AWS với chi phí 0 đồng và băng thông tối đa.

---

### Các đề mục kiến thức học & nghiên cứu trong tuần (Lịch học: Thứ 2 - Thứ 4 - Thứ 6):

| Thứ | Chủ đề trọng tâm | Chi tiết nội dung tìm hiểu & Từ khóa cốt lõi | Tài liệu & Công cụ học tập đề xuất |
| :---: | :--- | :--- | :--- |
| **Thứ 2**<br>(12/10) | **Amazon VPC, CIDR, Subnets & Internet Gateway** | • **Khái niệm VPC & CIDR:** Mạng ảo độc lập logic; quy hoạch IPv4 (`10.0.0.0/16` = 65.536 IPs, `/24` = 256 IPs); 5 địa chỉ IP dự trữ đặc biệt của AWS trong mỗi subnet.<br>• **Public vs Private Subnet:** Phân biệt qua Auto-assign Public IP và tuyến mặc định ra Internet Gateway.<br>• **Định tuyến & Multi-AZ:** Internet Gateway (IGW), cấu hình Local Route và Default Route (`0.0.0.0/0` -> `igw-xxxx`); tầm quan trọng của thiết kế tối thiểu 2 Availability Zones cho hệ thống Production. | • [AWS VPC Fundamentals](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)<br>• [Visual Subnet Calculator](https://www.davidc.net/sites/default/subnets/subnets.html)<br>• [VPC Route Tables Guide](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) |
| **Thứ 4**<br>(14/10) | **NAT Gateway & Bảo mật mạng (SG vs NACLs)** | • **NAT Gateway & Private Egress:** Giải quyết nhu cầu tải thư viện (`pip`, `yum`, `maven`) cho các Data Worker trong Private Subnet mà không mở cổng nhận kết nối từ Internet; so sánh NAT Gateway vs NAT Instance và khái niệm Elastic IP (EIP).<br>• **Security Groups (SG):** Hoạt động ở cấp độ máy chủ (Instance level), tính chất **Stateful**.<br>• **NACLs:** Hoạt động ở cấp độ mạng con (Subnet level), tính chất **Stateless**, đánh số thứ tự ưu tiên (Rule number).<br>• **Bastion Host:** Kiến trúc truy cập an toàn vào máy chủ trong Private Subnet. | • [AWS NAT Gateway Docs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)<br>• [Security Groups vs NACLs Comparison](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Security.html) |
| **Thứ 6**<br>(16/10) | **VPC Endpoints, Tối ưu Data Pipeline & Vẽ sơ đồ mạng** | • **Vấn đề chi phí Data Engineer:** Chi phí NAT Gateway Data Processing (~$0.045/GB) tăng rất cao khi cụm Spark trong Private Subnet đọc hàng TB dữ liệu từ S3.<br>• **VPC Endpoints (AWS PrivateLink):**<br>&emsp; + **Gateway Endpoint:** Cho Amazon S3 và DynamoDB (miễn phí hoàn toàn, định tuyến qua Route Table).<br>&emsp; + **Interface Endpoint:** Cho các dịch vụ AWS khác (tạo ENI có Private IP).<br>• **Thiết kế kiến trúc:** Vẽ hoàn chỉnh sơ đồ mạng Multi-AZ chuẩn Data Platform trên draw.io và ôn tập câu hỏi tình huống thiết kế mạng SAA. | • [VPC Endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)<br>• [AWS PrivateLink Architecture](https://aws.amazon.com/privatelink/)<br>• [draw.io AWS Icons](https://app.diagrams.net/) |

---

### Tiêu chí & Năng lực cần đạt sau tuần 2:

1. **Tư duy thiết kế mạng:** Tự tay vẽ và giải thích được một sơ đồ VPC hoàn chỉnh cho doanh nghiệp: vị trí đặt Load Balancer, Server xử lý dữ liệu và Database.
2. **Nắm rõ luồng đi của gói tin (Packet Flow):** Mô tả chính xác đường đi khi một máy chủ trong Private Subnet tải thư viện Python từ PyPI qua NAT Gateway.
3. **Tối ưu chi phí cho Data:** Hiểu rõ vì sao luôn luôn nên sử dụng **S3 Gateway Endpoint** trong các kiến trúc dữ liệu chạy bên trong VPC trên AWS.
