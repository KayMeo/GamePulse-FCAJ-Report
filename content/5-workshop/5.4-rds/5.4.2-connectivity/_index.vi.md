---
title: "Cấu hình kết nối cơ sở dữ liệu"
date: 2026-12-19
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

## Mục tiêu

Cấu hình kết nối mạng an toàn giữa EC2 instance của GamePulse và cơ sở dữ liệu PostgreSQL trên Amazon RDS mà không công khai cơ sở dữ liệu trực tiếp ra Internet.

## Bước 1: Kiểm tra cấu hình mạng

1. Truy cập Amazon RDS Console.
2. Chọn **Databases**.
3. Chọn `gamepulse-db`.
4. Mở tab **Connectivity & security**.

Cơ sở dữ liệu được triển khai trong VPC của ứng dụng và sử dụng kết nối mạng riêng.

Ghi nhận RDS endpoint và cổng PostgreSQL để sử dụng trong quá trình cấu hình ứng dụng.

Cổng mặc định của PostgreSQL là `5432`.

## Bước 2: Cấu hình kết nối với EC2

Amazon RDS hỗ trợ tự động cấu hình kết nối với EC2 instance.

Để thiết lập kết nối:

1. Chọn cơ sở dữ liệu RDS.
2. Mở menu **Actions**.
3. Chọn **Set up EC2 connection**.
4. Chọn EC2 instance của GamePulse.
5. Xác nhận cấu hình.

AWS có thể tự động tạo và liên kết các Security Group cần thiết để thiết lập kết nối giữa EC2 và RDS.

Môi trường GamePulse sử dụng các Security Group sau:

| Security Group | Mục đích |
|----------------|----------|
| ec2-rds-1 | Cho phép EC2 kết nối đến RDS |
| rds-ec2-1 | Cho phép kết nối PostgreSQL được cấp quyền từ EC2 |

![Cấu hình kết nối RDS](/images/14-rds-connectivity.png)

## Bước 3: Kiểm tra Security Group của RDS

Truy cập **EC2 > Security Groups** và chọn `rds-ec2-1`.

Kiểm tra inbound rule với cấu hình sau:

| Thông số | Giá trị |
|----------|---------|
| Type | PostgreSQL |
| Protocol | TCP |
| Port | 5432 |
| Source | ec2-rds-1 |

![Inbound rule của RDS Security Group](/images/05-rds-security-group.png)

Việc sử dụng Security Group làm nguồn truy cập cho phép cơ sở dữ liệu tiếp nhận kết nối từ các network interface EC2 được cấp quyền mà không phụ thuộc vào địa chỉ IP cố định của máy chủ ứng dụng.

Security Group của cơ sở dữ liệu không nên cho phép kết nối PostgreSQL từ `0.0.0.0/0`.

## Bước 4: Cấu hình xác thực cơ sở dữ liệu

GamePulse sử dụng thông tin xác thực PostgreSQL để kết nối ứng dụng với cơ sở dữ liệu.

IAM Database Authentication không được kích hoạt trong cấu hình triển khai hiện tại.

Thông tin xác thực được lưu trong cấu hình môi trường production thay vì đưa trực tiếp vào mã nguồn ứng dụng.

Các service sử dụng cấu hình kết nối cơ sở dữ liệu riêng biệt.

## Kết quả mong đợi

Máy chủ ứng dụng EC2 có thể kết nối đến Amazon RDS thông qua cổng TCP `5432` trong mạng riêng của VPC.

Quyền kết nối cơ sở dữ liệu được giới hạn bằng Security Group và RDS không cần truy cập trực tiếp từ Internet công cộng.