---
title: "Các bước chuẩn bị"
date: 2026-12-19
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

Trước khi bắt đầu workshop, người tham gia cần chuẩn bị các tài khoản, công cụ và kiến thức kỹ thuật cơ bản sau đây.

## Tài khoản AWS

Một tài khoản AWS đang hoạt động và có đủ quyền để khởi tạo, cấu hình các tài nguyên sau:

- Amazon VPC và Security Groups.
- Amazon EC2 và Amazon EBS.
- Amazon RDS for PostgreSQL.
- Amazon S3.
- AWS IAM roles và policies.
- AWS Systems Manager.
- Amazon CloudWatch và Amazon SNS.

Trong suốt workshop, các tài nguyên AWS sẽ được triển khai tại khu vực Asia Pacific (Sydney), với mã Region là ap-southeast-2.

Người tham gia cũng nên cấu hình AWS Budgets để theo dõi chi phí dự kiến và chi phí sử dụng tài nguyên thực tế.

## Tài khoản GitHub

Tài khoản GitHub được sử dụng để truy cập mã nguồn GamePulse và cấu hình quy trình triển khai ứng dụng.

Repository của dự án:

[GamePulse GitHub Repository](https://github.com/KayMeo/Project-GamePulse)

Người tham gia cần có quyền cấu hình GitHub Actions, repository secrets và quyền truy cập container image trong repository hoặc bản fork của mình.

## Các công cụ cần thiết

| Công cụ | Mục đích |
|---|---|
| Trình duyệt web | Truy cập AWS Management Console và GitHub. |
| Git | Sao chép và quản lý mã nguồn dự án. |
| SSH Client | Thiết lập kết nối ban đầu đến EC2 instance. |
| Visual Studio Code | Kiểm tra và chỉnh sửa các tệp cấu hình. |
| AWS CLI v2 | Tương tác với các dịch vụ AWS và kiểm tra cấu hình khi cần thiết. |

Docker Engine, Docker Compose và các công cụ PostgreSQL client sẽ được cài đặt trên EC2 instance trong quá trình thực hiện workshop.

## Kiến thức đề xuất

Người tham gia nên có kiến thức cơ bản về:

- Các thao tác dòng lệnh trên Linux.
- Địa chỉ IP, subnet và cổng mạng.
- Docker container và Docker Compose.
- Cơ sở dữ liệu PostgreSQL.
- Git và GitHub Actions.
- AWS IAM roles và permissions.

Không yêu cầu kiến thức chuyên sâu về phát triển ứng dụng hoặc kỹ thuật dữ liệu, vì workshop tập trung chủ yếu vào hạ tầng AWS, triển khai ứng dụng và bảo mật hệ thống.

## Lưu ý về bảo mật

Trước khi triển khai, cần đảm bảo:

- Kích hoạt xác thực đa yếu tố (MFA) cho tài khoản AWS.
- Không sử dụng tài khoản AWS root cho các thao tác triển khai thông thường.
- Không đưa mật khẩu, private key và thông tin xác thực lên GitHub.
- Lưu thông tin kết nối cơ sở dữ liệu trong các tệp cấu hình môi trường được bảo vệ.
- Giới hạn quyền truy cập SSH từ các nguồn được cho phép.
- Che thông tin định danh tài khoản AWS và các thông tin nhạy cảm trong tài liệu công khai.

## Lưu ý về chi phí

Workshop sử dụng các tài nguyên AWS có khả năng phát sinh chi phí.

Chi phí vận hành dự kiến của kiến trúc tham chiếu là khoảng $48.09 mỗi tháng trước khi áp dụng các chương trình giảm giá và AWS Credits, dựa trên các giả định được trình bày ở phần trước.

Người tham gia cần theo dõi mức sử dụng tài nguyên trong suốt workshop và xóa các tài nguyên không còn cần thiết sau khi hoàn thành.
