---
title: "Thiết lập Amazon EC2"
date: 2026-12-19
weight: 3
chapter: false
pre: "<b>5.3. </b>"
---

## Tổng quan

Amazon Elastic Compute Cloud (Amazon EC2) cung cấp môi trường điện toán cần thiết để triển khai và vận hành ứng dụng GamePulse.

Trong workshop này, một EC2 instance được triển khai trong public subnet. Máy chủ vận hành các thành phần ứng dụng thông qua Docker Compose, trong khi cơ sở dữ liệu PostgreSQL được quản lý riêng bằng Amazon RDS.

Phương pháp này giúp đơn giản hóa quá trình triển khai ứng dụng và giảm khối lượng công việc quản lý hạ tầng.

## Cấu hình EC2

Máy chủ ứng dụng GamePulse sử dụng cấu hình sau:

| Thông số | Cấu hình |
|---|---|
| Region | Asia Pacific (Sydney) |
| Instance type | t3.small |
| Hệ điều hành | Ubuntu Server 24.04 LTS |
| Kiến trúc bộ xử lý | x86_64 |
| vCPU | 2 |
| RAM | 2 GiB |
| Bộ nhớ lưu trữ EBS | 30 GiB |
| Swap | 2 GiB |
| Mạng | Public subnet |
| Địa chỉ Public IPv4 | Được kích hoạt |
| Phương thức triển khai | Docker Compose |

EC2 t3.small cung cấp môi trường điện toán có chi phí phù hợp với khối lượng công việc của hệ thống trình diễn.

Dung lượng swap 2 GiB được cấu hình nhằm hỗ trợ bộ nhớ trong quá trình triển khai container và vận hành ứng dụng.

## Mạng và bảo mật

EC2 instance được bảo vệ bằng một Security Group riêng.

Caddy tiếp nhận HTTPS qua TCP 443 và chuyển hướng HTTP trên TCP 80 sang HTTPS. Nguồn truy cập quản trị SSH (nếu cần) phải được giới hạn; Session Manager hỗ trợ quản trị không cần mở cổng SSH.

Các container ứng dụng giao tiếp thông qua mạng nội bộ của Docker. Các cổng API backend không được mở trực tiếp ra Internet.

EC2 instance kết nối với Amazon RDS thông qua mạng riêng bằng cổng PostgreSQL 5432.

## Các bước triển khai

Trong phần này, chúng ta sẽ thực hiện các công việc sau:

1. Cấu hình VPC và Security Groups.
2. Khởi tạo EC2 instance.
3. Kết nối đến máy chủ và chuẩn bị môi trường ứng dụng.

Sau khi hoàn thành các bước trên, EC2 instance sẽ sẵn sàng để kết nối cơ sở dữ liệu và triển khai ứng dụng.
