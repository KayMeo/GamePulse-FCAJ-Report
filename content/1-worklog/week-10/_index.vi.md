---
title: "Nhật ký công việc tuần 10"
weight: 10
chapter: false
pre: " <b>1.10. </b> "
---

### Mục tiêu tuần 10:

- Hoàn thành triển khai GamePulse trên AWS.
- Cấu hình bảo mật hạ tầng và kết nối database riêng tư.
- Xác minh tự động hóa triển khai và khả năng hoạt động của ứng dụng.
- Đánh giá chi phí vận hành và giám sát hạ tầng.
- Chuẩn bị tài liệu kỹ thuật và nội dung workshop.

### Các công việc trong tuần:

| STT | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 1 | Hoàn thiện cấu hình VPC, EC2, EBS và Security Group | 19/12/2026 | 19/12/2026 | [Amazon VPC](https://000003.awsfcaj.com/), [Amazon EC2](https://000004.awsfcaj.com/) |
| 2 | Cấu hình Amazon RDS PostgreSQL và khôi phục database trình diễn | 19/12/2026 | 19/12/2026 | [Amazon RDS](https://000005.awsfcaj.com/) |
| 3 | Cấu hình Amazon S3 và quyền IAM giới hạn cho EC2 | 19/12/2026 | 19/12/2026 | [IAM Roles for EC2](https://000048.awsfcaj.com/) |
| 4 | Triển khai container bằng Docker Compose và rà soát workflow GitHub Actions/GHCR | 19/12/2026 | 19/12/2026 | [GitHub Actions](https://docs.github.com/en/actions) |
| 5 | Xác minh Systems Manager, xác thực GitHub OIDC và SSM Run Command | 19/12/2026 | 19/12/2026 | [AWS Systems Manager](https://000031.awsfcaj.com/), [GitHub OIDC](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) |
| 6 | Đánh giá các hạn chế khi triển khai CloudFront và HTTPS | 19/12/2026 | 19/12/2026 | [Amazon CloudFront](https://000094.awsfcaj.com/) |
| 7 | Kiểm tra CloudWatch Alarm, SNS Notification và AWS Budgets | 19/12/2026 | 20/12/2026 | [Amazon CloudWatch](https://000008.awsfcaj.com/), [AWS Budgets](https://000007.awsfcaj.com/) |
| 8 | Xác minh khả năng truy cập website, API Health Check và kết nối database | 19/12/2026 | 20/12/2026 | [GamePulse Repository](https://github.com/KayMeo/Project-GamePulse) |
| 9 | Xây dựng sơ đồ kiến trúc AWS và dự toán chi phí hạ tầng hàng tháng | 19/12/2026 | 20/12/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 10 | Chuẩn bị blog kỹ thuật và tài liệu workshop song ngữ | 19/12/2026 | 20/12/2026 | [FCAJ Workshop Sample](https://workshop-sample.awsfcaj.com/) |
| 11 | Rà soát bảo mật hạ tầng, cấu hình tài nguyên và các hướng cải tiến | 21/12/2026 | 23/12/2026 (Dự kiến) | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| 12 | Rà soát tài liệu kỹ thuật, ảnh minh chứng và nội dung trình diễn | 24/12/2026 | 25/12/2026 (Dự kiến) | [FCAJ Workshop Sample](https://workshop-sample.awsfcaj.com/) |
| 13 | Cấu hình DuckDNS, triển khai HTTPS tự động bằng Caddy và Let's Encrypt, xác minh kết nối API công khai | 21/12/2026 | 21/12/2026 | [Caddy Automatic HTTPS](https://caddyserver.com/docs/automatic-https) |
| 14 | Xuất 1.000 bản ghi từ RDS sang CSV trên S3; đăng ký bảng AWS Glue Data Catalog và kiểm thử truy vấn bằng Athena | 21/12/2026 | 21/12/2026 | [Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/) |

### Kết quả đạt được trong tuần 10:

- Triển khai thành công ứng dụng GamePulse trên AWS.
- Cấu hình Amazon EC2 t3.small và Amazon RDS PostgreSQL sử dụng kết nối riêng tư tại Region Sydney.
- Khôi phục bộ dữ liệu trình diễn chứa 1.000 trò chơi.
- Xác minh các container Gateway, Catalog, Analytics và Admin đang hoạt động.
- Xác nhận website có thể truy cập và các Health Endpoint của Catalog và Analytics hoạt động thành công.
- Cấu hình quyền truy cập Amazon S3 giới hạn thông qua EC2 IAM Role.
- Xác minh khả năng quản trị từ xa an toàn bằng AWS Systems Manager.
- Kiểm thử thành công xác thực GitHub OIDC và thực thi lệnh từ xa bằng SSM trong workflow riêng biệt.
- Chuẩn bị các cơ chế giám sát hạ tầng và quản lý chi phí.
- Ước tính chi phí vận hành hạ tầng hàng tháng là 48,09 USD.
- Chuẩn bị sơ đồ kiến trúc AWS, blog kỹ thuật và tài liệu workshop song ngữ.

- Xác minh HTTPS và truy vấn phân tích snapshot bằng Amazon Athena cùng AWS Glue Data Catalog; đây không phải pipeline thu thập tự động.

### Các công việc dự kiến còn lại:

- Hoàn thành rà soát cấu hình hạ tầng và bảo mật.
- Xác định các hướng cải tiến về bảo mật, độ tin cậy và hiệu quả chi phí.
- Rà soát tài liệu kỹ thuật và chuẩn bị trình diễn dự án cuối kỳ.