---
title: "Khởi tạo cơ sở dữ liệu PostgreSQL"
date: 2026-12-19
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

## Mục tiêu

Trong phần này, chúng ta khởi tạo cơ sở dữ liệu PostgreSQL được quản lý bằng Amazon RDS để phục vụ ứng dụng GamePulse.

## Bước 1: Truy cập Amazon RDS

1. Đăng nhập vào AWS Management Console.
2. Chọn khu vực Asia Pacific (Sydney) (`ap-southeast-2`).
3. Tìm kiếm dịch vụ **RDS**.
4. Truy cập **Databases**.
5. Chọn **Create database**.

## Bước 2: Cấu hình database engine

Lựa chọn các thông số sau:

- Database creation method: **Standard create**.
- Engine type: **PostgreSQL**.
- Engine version: **PostgreSQL 18.4**.
- DB instance identifier: `gamepulse-db`.

Thiết lập thông tin xác thực của tài khoản quản trị cơ sở dữ liệu và lưu trữ chúng một cách an toàn.

Không đưa mật khẩu cơ sở dữ liệu vào mã nguồn hoặc commit lên Git repository.

## Bước 3: Cấu hình tài nguyên

Cơ sở dữ liệu GamePulse sử dụng cấu hình sau:

| Thông số | Cấu hình |
|----------|----------|
| DB instance class | db.t4g.micro |
| Kiểu triển khai | Single-AZ |
| Loại lưu trữ | General Purpose SSD (gp3) |
| Dung lượng lưu trữ | 20 GiB |
| Database engine | PostgreSQL |
| Region | ap-southeast-2 |

Instance class được lựa chọn nhằm tối ưu chi phí cho khối lượng công việc trình diễn hiện tại.

Kiểu triển khai Single-AZ giúp giảm chi phí hạ tầng nhưng không cung cấp mức độ sẵn sàng tương đương với Multi-AZ.

Trong **Additional configuration**, đặt tên database ban đầu là `gamepulse` để khớp với các chuỗi kết nối. Nếu database đã có sẵn thì không tạo lại.

## Bước 4: Cấu hình kết nối mạng

Tại phần **Connectivity**, thiết lập các thông số sau:

- Chọn VPC chứa EC2 instance của GamePulse.
- Chọn DB subnet group chứa các private subnet.
- Thiết lập **Public access** thành **No**.
- Sử dụng cổng PostgreSQL `5432`.
- Cấu hình Security Group cho phép máy chủ ứng dụng kết nối đến cơ sở dữ liệu.

Chi tiết cấu hình Security Group sẽ được trình bày trong phần tiếp theo.

## Bước 5: Khởi tạo và kiểm tra cơ sở dữ liệu

Kiểm tra lại cấu hình và chọn **Create database**.

Chờ đến khi trạng thái cơ sở dữ liệu chuyển thành **Available**.

![Cơ sở dữ liệu RDS của GamePulse](/images/12-rds-database.png)

Truy cập thông tin chi tiết của cơ sở dữ liệu và mở tab **Configuration** để kiểm tra database engine, instance class, kiểu triển khai và cấu hình lưu trữ.

![Cấu hình cơ sở dữ liệu RDS](/images/13-rds-configuration.png)

## Kết quả mong đợi

RDS instance `gamepulse-db` hoạt động và sẵn sàng tiếp nhận các kết nối PostgreSQL được cấp quyền từ môi trường ứng dụng.

Tại thời điểm này, hạ tầng cơ sở dữ liệu đã được khởi tạo. Kết nối mạng và dữ liệu ứng dụng sẽ được xác minh trong các phần tiếp theo.