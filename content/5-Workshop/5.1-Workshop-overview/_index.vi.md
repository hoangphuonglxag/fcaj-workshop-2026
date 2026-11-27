---
title: "Tổng quan về Workshop"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### 1. Giới thiệu về VPC Endpoints và Bảo mật Mạng Đám mây

Trong kiến trúc đám mây của Amazon Web Services (AWS), **Amazon S3** là dịch vụ lưu trữ đối tượng công cộng (Public Service) với các địa chỉ IP công cộng có thể truy cập qua Internet. Tuy nhiên, đối với các hệ thống dữ liệu doanh nghiệp, việc truyền tải dữ liệu nội bộ qua mạng Internet công cộng tiềm ẩn nhiều rủi ro về an ninh mạng và vi phạm các quy chuẩn tuân thủ bảo mật dữ liệu.

Để giải quyết bài toán này, AWS cung cấp giải pháp **VPC Endpoints (kết nối qua AWS PrivateLink)**:
* **VPC Endpoints** là các thành phần mạng ảo hóa có tính sẵn sàng cao, dự phòng đa vùng và co giãn tự động. 
* Chúng cho phép các tài nguyên điện toán (như máy chủ EC2, container EKS, hoặc các hàm AWS Lambda) thiết lập kết nối an toàn, trực tiếp tới các dịch vụ của AWS hoàn toàn thông qua mạng xương sống nội bộ của AWS (AWS Private Global Backbone) mà **không cần đi qua Internet công cộng**, không cần gán Public IP, và không phụ thuộc vào Internet Gateway hay NAT Gateway.

---

### 2. Phân loại hai giải pháp VPC Endpoint cho Amazon S3

AWS cung cấp hai cơ chế endpoint riêng biệt với kiến trúc và trường hợp sử dụng khác nhau:

| Tiêu chí so sánh | Gateway VPC Endpoint | Interface VPC Endpoint (AWS PrivateLink) |
|---|---|---|
| **Cơ chế hoạt động** | Cấu hình tuyến đường (Route) trong Route Table của VPC | Tạo Elastic Network Interface (ENI) với IP riêng trong Subnet |
| **Giao thức phân giải** | Tiền tố dịch vụ (Prefix List: `pl-xxxx`) | Phân giải tên miền qua Private DNS |
| **Phạm vi hỗ trợ** | Chỉ các tài nguyên nằm trực tiếp bên trong VPC | Hỗ trợ cả tài nguyên trong VPC, VPC khác (Peering), và **On-Premises** |
| **Chi phí vận hành** | **Miễn phí hoàn toàn** (Zero Cost) | Tính phí theo giờ sử dụng ENI và dung lượng GB truyền tải |
| **Dịch vụ hỗ trợ** | Amazon S3 và Amazon DynamoDB | Hầu hết các dịch vụ AWS và ứng dụng đối tác |

---

### 3. Tổng quan về Kịch bản Thực hành trong Workshop

Bài workshop này tập trung hiện thực hóa mô hình **truy cập Hybrid an toàn vào Amazon S3** bằng cách kết hợp cả hai loại VPC Endpoint trong một môi trường mạng doanh nghiệp mô phỏng gồm 2 VPC:

1. **VPC Cloud (Đại diện cho Hạ tầng Đám mây AWS):**
   * Chứa các tài nguyên đám mây nội bộ (máy chủ EC2 trong Private Subnet).
   * Triển khai **Gateway VPC Endpoint** để các ứng dụng nội bộ đọc/ghi dữ liệu vào Amazon S3 với tốc độ tối đa, độ trễ thấp và hoàn toàn miễn phí mà không cần mở cổng ra ngoài Internet.
2. **VPC On-Premise (Mô phỏng Trung tâm Dữ liệu Doanh nghiệp):**
   * Mô phỏng hệ thống mạng tại trụ sở hoặc chi nhánh của doanh nghiệp (On-premises Datacenter/Factory).
   * Sử dụng máy chủ ảo chạy phần mềm **StrongSwan IPsec VPN** kết nối tới **AWS Transit Gateway** để thiết lập đường truyền VPN Site-to-Site mã hóa an toàn.
   * Triển khai **Interface VPC Endpoint (AWS PrivateLink)** để các máy chủ tại trung tâm dữ liệu on-premises có thể truy vấn và truyền dữ liệu trực tiếp vào Amazon S3 trên Cloud thông qua dải địa chỉ IP riêng nội bộ (Private IP).

![Sơ đồ kiến trúc tổng quan Workshop VPC Endpoint](/images/5-Workshop/5.1-Workshop-overview/diagram1.png)

---

### 4. Mối liên hệ thực tiễn với Dự án Nền tảng Dữ liệu GHN

Kiến thức thực hành từ bài workshop này đóng vai trò nền tảng khi thiết kế và vận hành các hệ thống dữ liệu phân tán quy mô lớn như **GHN Logistics Analytics Platform**:
* **Bảo vệ luồng dữ liệu nhạy cảm:** Vận đơn và thông tin khách hàng lưu trữ trong các S3 Bucket (`raw`, `bronze`, `silver`) được cô lập ở mức mạng; việc truy xuất chỉ được phép thực hiện từ các Subnet nội bộ thông qua VPC Endpoint.
* **Tối ưu hóa chi phí truyền tải:** Việc sử dụng Gateway Endpoint cho S3 và DynamoDB giúp hệ thống tiết kiệm hàng trăm USD chi phí băng thông NAT Gateway mỗi tháng khi xử lý lượng lớn dữ liệu micro-batch.
* **Chống rò rỉ dữ liệu (Data Exfiltration Prevention):** Thông qua tính năng **VPC Endpoint Policies**, quản trị viên có thể thiết lập các chính sách nghiêm ngặt, chỉ cho phép luồng dữ liệu truy cập vào đúng các Bucket được chỉ định của doanh nghiệp, ngăn chặn hoàn toàn nguy cơ nhân viên hoặc mã độc đẩy dữ liệu ra các S3 Bucket cá nhân bên ngoài.
