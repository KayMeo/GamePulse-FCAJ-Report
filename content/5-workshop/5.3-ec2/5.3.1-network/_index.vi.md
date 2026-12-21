---
title: "Cấu hình VPC và Security Groups"
date: 2026-12-19
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

## Tổng quan

Amazon Virtual Private Cloud (Amazon VPC) cung cấp môi trường mạng cách ly cho ứng dụng GamePulse.

Máy chủ ứng dụng được đặt trong public subnet để cung cấp khả năng kết nối Internet, trong khi cơ sở dữ liệu Amazon RDS được đặt trong private subnet nhằm ngăn chặn truy cập công khai trực tiếp.

Trong phần này, chúng ta sẽ cấu hình hạ tầng mạng và Security Groups cần thiết cho quá trình giao tiếp giữa ứng dụng và cơ sở dữ liệu.

## 1. Cấu hình VPC

1. Đăng nhập vào AWS Management Console.
2. Chọn Region Asia Pacific (Sydney).
3. Tìm kiếm dịch vụ **VPC** trên thanh tìm kiếm AWS.
4. Truy cập **Your VPCs**.
5. Chọn VPC hiện có phù hợp hoặc tạo một VPC mới cho ứng dụng.

![Cấu hình VPC](/images/01-vpc.png)

VPC cung cấp phạm vi mạng cho EC2 instance và cơ sở dữ liệu Amazon RDS.

## 2. Cấu hình subnet

Truy cập **Subnets** trong VPC Console.

Chuẩn bị các thành phần mạng sau:

- Một public subnet dành cho máy chủ ứng dụng EC2.
- Các private subnet dành cho RDS DB subnet group.
- Các subnet cơ sở dữ liệu được phân bố tại ít nhất hai Availability Zone.

![Cấu hình subnet](/images/02-subnets.png)

Mặc dù cơ sở dữ liệu sử dụng mô hình triển khai Single-AZ, RDS DB subnet group thông thường vẫn yêu cầu các subnet thuộc ít nhất hai Availability Zone.

## 3. Cấu hình Internet Gateway và Route Tables

1. Truy cập **Internet gateways**.
2. Đảm bảo Internet Gateway đã được gắn với VPC.
3. Truy cập **Route tables**.
4. Chọn route table được liên kết với public subnet.
5. Đảm bảo các tuyến đường sau đã được cấu hình.

| Destination | Target |
|---|---|
| VPC CIDR | local |
| 0.0.0.0/0 | Internet Gateway |

![Cấu hình Public Route Table](/images/03-route-table.png)

Tuyến đường công khai cho phép EC2 instance giao tiếp với Internet khi được cấp địa chỉ Public IPv4.

Các private subnet dành cho cơ sở dữ liệu không nên có tuyến đường trực tiếp đến Internet Gateway.

Kiến trúc tham chiếu không yêu cầu sử dụng NAT Gateway.

## 4. Cấu hình Security Group cho EC2

1. Truy cập **Security Groups**.
2. Chọn **Create security group** nếu chưa có Security Group phù hợp.
3. Nhập tên mô tả, ví dụ `gamepulse-ec2-sg`.
4. Chọn VPC của ứng dụng.
5. Cấu hình các inbound rules.

| Type | Protocol | Port | Source |
|---|---|---:|---|
| HTTP | TCP | 80 | 0.0.0.0/0 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |
| SSH | TCP | 22 | Các nguồn được cấp quyền |

![Security Group của EC2](/images/04-ec2-security-group.png)

Cổng TCP 80 phục vụ chuyển hướng HTTP và xác thực tên miền khi cần; TCP 443 phục vụ website qua HTTPS. Ảnh trên ghi nhận cấu hình ban đầu; quy tắc HTTPS được bổ sung khi triển khai Caddy và DuckDNS ngày 21/12/2026.

Quyền truy cập SSH được sử dụng để cấu hình máy chủ ban đầu và phục vụ quy trình triển khai hiện tại. Nguồn truy cập cần được giới hạn trong phạm vi phù hợp.

Các cổng ứng dụng nội bộ 3001, 3002 và 3003 không cần mở công khai vì các yêu cầu từ người dùng được xử lý thông qua Caddy Gateway.

Kết nối outbound cần cho phép máy chủ truy cập các dịch vụ AWS cần thiết, container registry và cơ sở dữ liệu.

## 5. Cấu hình Security Group cho RDS

Tạo một Security Group riêng dành cho Amazon RDS.

1. Chọn **Create security group**.
2. Nhập tên mô tả, ví dụ `gamepulse-rds-sg`.
3. Chọn cùng VPC với EC2 instance.
4. Cấu hình inbound rule sau.

| Type | Protocol | Port | Source |
|---|---|---:|---|
| PostgreSQL | TCP | 5432 | EC2 Security Group |

![Security Group của RDS](/images/05-rds-security-group.png)

Thay vì cho phép kết nối cơ sở dữ liệu từ các địa chỉ IP công khai, Security Group của RDS sử dụng Security Group của EC2 làm nguồn truy cập.

Cấu hình này cho phép máy chủ ứng dụng kết nối đến PostgreSQL mà không cần mở cơ sở dữ liệu trực tiếp ra Internet.

## 6. Kiểm tra cấu hình mạng

Trước khi tiếp tục, cần đảm bảo:

- EC2 và RDS sử dụng cùng một VPC.
- Public subnet có tuyến đường đến Internet Gateway.
- Security Group của EC2 cho phép HTTP (TCP 80) và HTTPS (TCP 443).
- Quyền truy cập quản trị bằng SSH được giới hạn phù hợp.
- Security Group của RDS cho phép kết nối PostgreSQL từ Security Group của EC2.
- Cổng PostgreSQL 5432 không được mở công khai.
- Các cổng API backend nội bộ không được mở công khai.

## Kết quả mong đợi

Hạ tầng mạng đã sẵn sàng phục vụ ứng dụng GamePulse.

Người dùng có thể truy cập máy chủ ứng dụng thông qua Internet, trong khi kết nối cơ sở dữ liệu được giới hạn cho các tài nguyên ứng dụng được cấp quyền trong VPC.

Trong phần tiếp theo, chúng ta sẽ thực hiện cấu hình và khởi tạo EC2 instance.
