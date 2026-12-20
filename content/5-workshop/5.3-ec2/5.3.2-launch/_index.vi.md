---
title: "Khởi tạo EC2 Instance"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

### Mục tiêu

Khởi tạo Amazon EC2 Instance để triển khai ứng dụng GamePulse và các dịch vụ chạy dưới dạng container.

### 1. Cấu hình EC2 Instance

1. Truy cập AWS Management Console.
2. Điều hướng đến **EC2 → Instances**.
3. Chọn **Launch instances**.
4. Cấu hình Instance theo các thông số sau:

| Thông số | Cấu hình |
|---|---|
| Region | Asia Pacific (Sydney) |
| Hệ điều hành | Ubuntu Server 24.04 LTS |
| Kiến trúc | 64-bit (x86) |
| Instance type | t3.small |
| vCPU | 2 |
| RAM | 2 GiB |
| Lưu trữ | 30 GiB gp3 |
| Mạng | Public subnet |
| Public IPv4 | Enabled |

5. Chọn hoặc tạo Key Pair để phục vụ việc truy cập quản trị.
6. Chọn VPC, Public Subnet và Security Group đã cấu hình ở phần trước.
7. Kiểm tra lại thông số và chọn **Launch instance**.

### 2. Kiểm tra trạng thái Instance

Truy cập danh sách EC2 Instance và xác nhận Instance đang ở trạng thái **Running**.

![Thông tin EC2 Instance](/images/06-ec2-instance.png)

### 3. Kiểm tra cấu hình Instance

Mở tab **Details** để kiểm tra hệ điều hành, AMI và các thiết lập của Instance.

Trong hệ thống GamePulse, tính năng Termination Protection được bật nhằm hạn chế nguy cơ vô tình xóa Instance.

![Chi tiết cấu hình EC2](/images/07-ec2-details.png)

### 4. Kiểm tra lưu trữ EBS

Mở tab **Storage** và xác nhận Instance sử dụng ổ đĩa General Purpose SSD (gp3) có dung lượng 30 GiB.

![Cấu hình lưu trữ EC2](/images/08-ec2-storage.png)

Ổ đĩa EBS được sử dụng để lưu trữ hệ điều hành, Docker Image, mã nguồn ứng dụng và dữ liệu xử lý tạm thời.

### Kết quả mong đợi

EC2 Instance hoạt động trong Public Subnet và sẵn sàng cho quá trình chuẩn bị môi trường triển khai ứng dụng.
