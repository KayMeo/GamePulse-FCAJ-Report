---
title: "Thiết lập Amazon RDS"
date: 2026-12-19
weight: 4
chapter: false
pre: "<b>5.4. </b>"
---

## Tổng quan

Amazon Relational Database Service (Amazon RDS) được sử dụng làm dịch vụ cơ sở dữ liệu được quản lý cho nền tảng GamePulse.

Thay vì triển khai PostgreSQL trực tiếp trên EC2, GamePulse sử dụng một RDS instance riêng biệt nhằm tách biệt tài nguyên ứng dụng với cơ sở dữ liệu và đơn giản hóa quá trình quản trị.

Cơ sở dữ liệu lưu trữ thông tin trò chơi, lịch sử giá, dữ liệu phân tích và dữ liệu vận hành hệ thống.

RDS được triển khai trong cùng VPC với máy chủ ứng dụng, sử dụng kết nối mạng riêng và giới hạn truy cập thông qua Security Group.

## Mục tiêu

- Khởi tạo cơ sở dữ liệu PostgreSQL trên Amazon RDS.
- Cấu hình kết nối cơ sở dữ liệu qua mạng riêng.
- Giới hạn quyền truy cập bằng Security Group.
- Kiểm tra kết nối mã hóa từ Amazon EC2.
- Xác minh dữ liệu GamePulse đã được khôi phục.

## Nội dung

- [5.4.1. Khởi tạo cơ sở dữ liệu PostgreSQL](5.4.1-create-a-postgresql-database/)
- [5.4.2. Cấu hình kết nối cơ sở dữ liệu](5.4.2-configure-database-connectivity/)
- [5.4.3. Kiểm tra truy cập cơ sở dữ liệu](5.4.3-verify-database-access/)