---
title: "Kiến trúc và tổng quan"
date: 2026-12-19
weight: 1
chapter: false
pre: "<b>5.1. </b>"
---

## Tổng quan

GamePulse là nền tảng web được thiết kế nhằm hỗ trợ người dùng khám phá trò chơi điện tử, theo dõi giá bán và tiếp cận các thông tin phân tích.

Trong workshop này, chúng ta sẽ triển khai ứng dụng GamePulse dưới dạng container trên AWS bằng Amazon EC2, Amazon RDS for PostgreSQL và Amazon S3.

Kiến trúc được thiết kế nhằm cân bằng giữa tính đơn giản trong triển khai, bảo mật và chi phí vận hành đối với một ứng dụng quy mô nhỏ.

## Kiến trúc hệ thống

![Kiến trúc AWS của GamePulse](/images/gamepulse-aws-architecture.png)

Hệ thống được triển khai tại khu vực Asia Pacific (Sydney), với mã Region là ap-southeast-2.

### Các thành phần chính

| Thành phần | Vai trò |
|---|---|
| Amazon VPC | Cung cấp môi trường mạng cách ly cho ứng dụng và cơ sở dữ liệu. |
| Amazon EC2 | Vận hành ứng dụng container bằng Docker Compose. |
| Amazon EBS | Cung cấp bộ nhớ lưu trữ cho EC2. |
| Amazon RDS | Cung cấp cơ sở dữ liệu PostgreSQL được quản lý trong mạng riêng. |
| Amazon S3 | Lưu trữ dữ liệu thô và dữ liệu lưu trữ dài hạn. |
| Internet Gateway | Cung cấp kết nối Internet cho public subnet. |
| Security Groups | Kiểm soát quyền truy cập mạng vào EC2 và RDS. |
| AWS IAM | Quản lý quyền truy cập các tài nguyên AWS. |
| AWS STS | Cung cấp thông tin xác thực AWS tạm thời. |
| AWS Systems Manager | Hỗ trợ quản lý máy chủ từ xa một cách an toàn. |
| Amazon CloudWatch | Giám sát các chỉ số và cảnh báo của hạ tầng. |
| Amazon SNS | Gửi thông báo liên quan đến hoạt động hệ thống. |
| AWS Budgets | Hỗ trợ theo dõi chi phí và cảnh báo ngân sách. |
| AWS Glue Data Catalog | Lưu metadata bảng dữ liệu snapshot trên Amazon S3. |
| Amazon Athena | Truy vấn SQL trên dữ liệu snapshot trong S3. |
| GitHub Actions | Tự động hóa kiểm tra, xây dựng image và triển khai ứng dụng. |
| GitHub Container Registry | Lưu trữ các container image của ứng dụng. |

### Phạm vi báo cáo cá nhân

Báo cáo tập trung phân tích Amazon EC2, Amazon RDS và AWS IAM, cùng các cấu hình mạng, triển khai và quản trị liên quan. Kiến trúc trên mô tả toàn bộ dự án nhóm, bao gồm các dịch vụ hỗ trợ và luồng phân tích bổ sung đã kiểm chứng ngày 21/12/2026: xuất snapshot 1.000 game từ PostgreSQL sang S3, đăng ký bảng Glue Data Catalog và truy vấn Athena. Luồng này không phải kết nối trực tiếp của Athena vào RDS và chưa được tự động hóa.

## Kiến trúc ứng dụng

Ứng dụng được vận hành trên Amazon EC2 t3.small thông qua Docker Compose.

Các thành phần của ứng dụng bao gồm:

- Caddy Gateway và giao diện Vue.js.
- Catalog API.
- Analytics API.
- Admin API.
- Pipeline thu thập và xử lý dữ liệu bằng Python, được kích hoạt riêng khi cần thiết.

Caddy đóng vai trò là điểm tiếp nhận các yêu cầu web và chuyển tiếp yêu cầu API đến các dịch vụ backend tương ứng.

Các dịch vụ backend kết nối với Amazon RDS thông qua giao thức PostgreSQL trên cổng TCP 5432. Cơ sở dữ liệu không cho phép truy cập công khai từ Internet.

## Triển khai và bảo mật

Workflow `deploy.yml` định nghĩa quy trình build image, push lên GitHub Container Registry và cập nhật EC2 thông qua SSH. Môi trường demo được xác minh với các image đã chuẩn bị trên EC2; không khẳng định toàn bộ workflow triển khai đã chạy thành công end-to-end.

Một workflow riêng biệt được sử dụng để kiểm chứng khả năng xác thực AWS thông qua OpenID Connect (OIDC) và thực thi lệnh từ xa bằng AWS Systems Manager.

Quá trình kiểm chứng này cho thấy khả năng sử dụng thông tin xác thực tạm thời và cơ chế quản lý truy cập từ xa thay cho AWS access key dài hạn.

## Dự toán chi phí vận hành

Bảng dự toán dưới đây được xây dựng bằng AWS Pricing Calculator cho kịch bản vận hành hệ thống trong một tháng.

![Dự toán chi phí AWS hàng tháng](/images/gamepulse-aws-cost-estimate.png)

| Dịch vụ | Chi phí dự kiến hàng tháng |
|---|---:|
| Amazon EC2 và EBS | $22.15 |
| Amazon RDS và bộ nhớ lưu trữ | $21.01 |
| Amazon S3 | $0.13 |
| AWS Data Transfer | $1.14 |
| Địa chỉ Public IPv4 | $3.65 |
| **Tổng chi phí dự kiến** | **$48.09** |

Dự toán giả định hệ thống hoạt động liên tục khoảng 730 giờ mỗi tháng, sử dụng 30 GB bộ nhớ EC2, 20 GB bộ nhớ cơ sở dữ liệu và 5 GB lưu trữ S3 Standard.

Tổng chi phí được lấy trực tiếp từ AWS Pricing Calculator. Chênh lệch nhỏ giữa tổng chi phí và các khoản riêng lẻ có thể xuất phát từ việc làm tròn số.

Dự toán chưa bao gồm AWS Credits, các chương trình giảm giá, chi phí giám sát bổ sung, thông báo và những khoản phí phát sinh tùy theo mức sử dụng thực tế.

Dự toán cơ sở được lập trước thử nghiệm Athena/Glue và chưa bao gồm chi phí truy vấn Athena hay Glue Data Catalog phát sinh.

## Mục tiêu workshop

Sau khi hoàn thành workshop, người tham gia có thể:

- Cấu hình mạng cách ly bằng Amazon VPC và Security Groups.
- Khởi tạo và chuẩn bị môi trường Amazon EC2.
- Cấu hình cơ sở dữ liệu Amazon RDS PostgreSQL trong mạng riêng.
- Triển khai ứng dụng container bằng Docker Compose.
- Cấu hình quyền IAM và AWS Systems Manager.
- Kiểm chứng xác thực GitHub OIDC và thực thi lệnh từ xa an toàn.
- Kiểm tra hoạt động của hạ tầng và ứng dụng.
- Dọn dẹp tài nguyên AWS để tránh phát sinh chi phí không cần thiết.

## Giới hạn của kiến trúc

Kiến trúc hiện tại hướng đến môi trường trình diễn ứng dụng quy mô nhỏ.

Hệ thống sử dụng một EC2 instance và cơ sở dữ liệu RDS Single-AZ, do đó chưa cung cấp khả năng tự động mở rộng hoặc tính sẵn sàng cao.

Website trình diễn có thể truy cập qua HTTPS tại https://pjgamepulse.duckdns.org. Caddy tự động quản lý chứng chỉ TLS thông qua Let's Encrypt, trong khi DuckDNS cung cấp khả năng phân giải tên miền. Các cơ chế bảo mật và đảm bảo tính sẵn sàng bổ sung vẫn là hướng cải tiến trong tương lai.