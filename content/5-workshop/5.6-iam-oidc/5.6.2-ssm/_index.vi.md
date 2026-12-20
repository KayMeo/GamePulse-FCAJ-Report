---
title: "Cấu hình AWS Systems Manager"
date: 2026-12-19
weight: 2
chapter: false
pre: "<b>5.6.2. </b>"
---

## Mục tiêu

Cấu hình AWS Systems Manager nhằm cung cấp khả năng quản lý tập trung và truy cập quản trị an toàn đến EC2 instance của GamePulse.

AWS Systems Manager cho phép quản trị viên tương tác với các instance được quản lý mà không yêu cầu kết nối SSH trực tiếp từ bên ngoài.

## Bước 1: Kiểm tra điều kiện cần thiết

EC2 instance cần đáp ứng các điều kiện sau:

- SSM Agent đã được cài đặt và đang hoạt động.
- IAM Role có quyền sử dụng Systems Manager.
- Có khả năng kết nối mạng đến các AWS Systems Manager service endpoint cần thiết.
- Quản trị viên có quyền IAM phù hợp.

Cấu hình IAM Role đã được trình bày trong mục 5.6.1.

## Bước 2: Kiểm tra SSM Agent

Các AWS Ubuntu image có thể được cài đặt sẵn SSM Agent.

Đối với phiên bản được quản lý thông qua Snap, kiểm tra trạng thái bằng lệnh:

```bash
sudo snap services amazon-ssm-agent
```

Đối với phiên bản được cài đặt dưới dạng system package, sử dụng:

```bash
sudo systemctl status amazon-ssm-agent
```

Sử dụng lệnh tương ứng với phương thức cài đặt hiện tại.

SSM Agent cần hoạt động và có khả năng giao tiếp với AWS Systems Manager.

## Bước 3: Kiểm tra kết nối mạng

SSM Agent giao tiếp với các AWS service endpoint thông qua kết nối HTTPS chiều ra.

Đảm bảo EC2 instance có thể thiết lập các kết nối cần thiết thông qua cổng TCP `443`.

EC2 instance của GamePulse sử dụng kết nối Internet để truy cập các AWS Systems Manager service endpoint.

Đối với môi trường private không có kết nối Internet, có thể sử dụng các VPC interface endpoint phù hợp.

## Bước 4: Kiểm tra managed node

1. Truy cập AWS Systems Manager Console.
2. Chọn **Fleet Manager**.
3. Mở danh sách managed nodes.
4. Tìm EC2 instance của GamePulse.
5. Kiểm tra instance đang ở trạng thái online.

![Managed node của GamePulse trên Systems Manager](/images/21-ssm-managed-node.png)

Trạng thái online cho biết instance đã được đăng ký với Systems Manager và đang giao tiếp với dịch vụ.

## Bước 5: Kết nối bằng Session Manager

1. Truy cập **EC2 > Instances**.
2. Chọn EC2 instance của GamePulse.
3. Chọn **Connect**.
4. Mở tab **Session Manager**.
5. Chọn **Connect**.

Sau khi thiết lập phiên kết nối, thực hiện các lệnh kiểm tra cơ bản:

```bash
whoami
uptime
cat /etc/os-release | grep PRETTY_NAME
```

![Kết nối EC2 thông qua Session Manager](/images/09-ec2-connection.png)

Phiên terminal cho phép quản trị viên được cấp quyền kiểm tra hệ điều hành và quản lý tài nguyên ứng dụng.

## Lợi ích của Session Manager

Session Manager cung cấp các lợi ích sau:

- Truy cập quản trị mà không cần kết nối SSH trực tiếp từ bên ngoài.
- Kiểm soát quyền truy cập thông qua AWS IAM.
- Giảm sự phụ thuộc vào việc phân phối SSH Key.
- Quản lý tập trung các instance đã đăng ký.
- Hỗ trợ ghi log phiên làm việc khi được cấu hình.

Quy trình triển khai hiện tại của GamePulse vẫn sử dụng SSH. Session Manager cung cấp thêm phương thức truy cập quản trị và tạo nền tảng cho việc cải tiến quy trình triển khai trong tương lai.

## Kết quả mong đợi

EC2 instance của GamePulse xuất hiện dưới dạng managed node online trong AWS Systems Manager.

Quản trị viên được cấp quyền có thể thiết lập phiên terminal thông qua Session Manager mà không cần mở thêm inbound port cho phương thức truy cập này.