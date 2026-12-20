---
title: "IAM và truy cập an toàn"
date: 2026-12-19
weight: 6
chapter: false
pre: "<b>5.6. </b>"
---

## Tổng quan

Bảo mật là một yếu tố quan trọng trong quá trình triển khai ứng dụng trên AWS.

GamePulse sử dụng AWS Identity and Access Management (IAM) để kiểm soát quyền truy cập tài nguyên, AWS Systems Manager để quản lý EC2 instance và GitHub OpenID Connect (OIDC) để thiết lập thông tin xác thực AWS tạm thời cho GitHub Actions.

Các dịch vụ này giúp giảm sự phụ thuộc vào thông tin xác thực AWS dài hạn và kiểm soát quyền truy cập tài nguyên đám mây.

Quá trình triển khai áp dụng nguyên tắc đặc quyền tối thiểu (Least Privilege), trong đó quyền truy cập được cấp dựa trên chức năng của từng thành phần.

## Mục tiêu

- Cấu hình IAM Role cho Amazon EC2.
- Giới hạn quyền truy cập Amazon S3 bằng IAM Policy.
- Quản lý EC2 instance bằng AWS Systems Manager.
- Thiết lập cơ chế liên kết danh tính giữa GitHub Actions và AWS.
- Kiểm tra khả năng thực thi lệnh từ xa an toàn mà không cần SSH.

## Nội dung

- [5.6.1. Cấu hình EC2 IAM Role](5.6.1-configure-ec2-iam-role/)
- [5.6.2. Cấu hình AWS Systems Manager](5.6.2-configure-aws-systems-manager/)
- [5.6.3. Cấu hình GitHub OIDC Federation](5.6.3-configure-github-oidc-federation/)
- [5.6.4. Kiểm tra thực thi lệnh từ xa an toàn](5.6.4-test-secure-remote-execution/)