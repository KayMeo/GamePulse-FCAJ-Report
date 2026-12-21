---
title: "2. Đề xuất dự án"
weight: 2
---

# GamePulse – Nền tảng phân tích dữ liệu trò chơi

## Ứng dụng khám phá và phân tích dữ liệu trò chơi trên AWS

### 1. Tóm tắt dự án

GamePulse là nền tảng phân tích dữ liệu trên điện toán đám mây, hỗ trợ người dùng tìm kiếm, so sánh và phân tích trò chơi điện tử thông qua một ứng dụng web tập trung.

Hệ thống thu thập thông tin từ nhiều nguồn dữ liệu bên ngoài, bao gồm Steam và IsThereAnyDeal, sau đó chuyển đổi dữ liệu gốc thành các tập dữ liệu có cấu trúc phục vụ phân tích.

Dự án kết hợp thu thập dữ liệu tự động, cơ sở dữ liệu phân tích, các dịch vụ backend, trực quan hóa dữ liệu và công cụ quản trị trong môi trường triển khai AWS.

Phạm vi ban đầu tập trung vào khoảng 1.000 trò chơi nhằm xây dựng nền tảng có khả năng mở rộng với chi phí vận hành phù hợp.

### 2. Phân tích vấn đề

#### Thực trạng

Thông tin trò chơi điện tử hiện được phân tán trên nhiều nền tảng và dịch vụ khác nhau. Người dùng thường phải truy cập nhiều website để thu thập thông tin về trò chơi, lượng người chơi, đánh giá và lịch sử giá.

Điều này dẫn đến những vấn đề:

- Dữ liệu phân tán và thiếu nhất quán.
- Khó khăn trong việc so sánh xu hướng theo thời gian.
- Hạn chế trong việc theo dõi biến động thị trường.
- Tốn thời gian tổng hợp và phân tích dữ liệu thủ công.
- Thiếu hệ thống giám sát chất lượng và độ mới của dữ liệu.

Về mặt kỹ thuật, quá trình thu thập dữ liệu liên tục còn gặp các vấn đề về giới hạn API, lưu trữ, xử lý, bảo mật và vận hành hệ thống.

#### Giải pháp đề xuất

GamePulse xây dựng một nền tảng tập trung với các chức năng:

- Tìm kiếm, lọc và sắp xếp trò chơi.
- Hiển thị thông tin chi tiết và dữ liệu lịch sử.
- So sánh nhiều trò chơi.
- Dashboard phân tích thể loại, nền tảng, lượng người chơi và giá bán.
- Thu thập và chuyển đổi dữ liệu tự động.
- Quản trị danh sách trò chơi và giám sát pipeline.
- Triển khai, bảo mật và vận hành trên AWS.

#### Lợi ích

Nền tảng giúp giảm thời gian tổng hợp thông tin thủ công, đồng thời tạo cơ sở cho việc phát triển các chức năng phân tích chuyên sâu trong tương lai.

Dự án cũng xây dựng nền tảng kỹ thuật có thể tái sử dụng cho triển khai cloud, kỹ thuật dữ liệu và quản lý vận hành hệ thống.

### 3. Kiến trúc giải pháp

![Sơ đồ kiến trúc AWS tổng thể GamePulse](/images/gamepulse-aws-architecture.png)

#### Lớp giao diện

Ứng dụng Vue.js cung cấp giao diện khám phá trò chơi, so sánh và trực quan hóa các chỉ số phân tích.

Giao diện quản trị được tách riêng để hỗ trợ quản lý và giám sát hệ thống.

#### Lớp ứng dụng

| Dịch vụ | Trách nhiệm |
|---|---|
| Catalog Service | Tìm kiếm, thông tin chi tiết, bộ lọc và dữ liệu lịch sử |
| Analytics Service | Phân tích thống kê và xu hướng thị trường |
| Admin Service | Xác thực, quản lý trò chơi theo dõi, pipeline và nhật ký hoạt động |

Các dịch vụ được triển khai bằng TypeScript và Express, kết nối tới PostgreSQL.

Docker chuẩn hóa môi trường thực thi, trong khi Caddy đóng vai trò reverse proxy và phục vụ giao diện web.

#### Lớp xử lý dữ liệu

Pipeline Python thu thập dữ liệu từ các API bên ngoài. Dữ liệu gốc được lưu trữ trước khi xử lý.

dbt thực hiện chuẩn hóa, chuyển đổi và xây dựng các mô hình dữ liệu phục vụ phân tích.

| Schema | Mục đích |
|---|---|
| raw | Dữ liệu phản hồi API gốc |
| staging | Làm sạch và chuẩn hóa dữ liệu |
| core | Bảng chiều và dữ liệu lịch sử |
| marts | Dữ liệu tổng hợp phục vụ API và dashboard |
| ops | Nhật ký pipeline và chất lượng dữ liệu |
| admin | Tài khoản và dữ liệu quản trị |

#### Lớp hạ tầng

Amazon EC2 cung cấp môi trường vận hành ứng dụng container, trong khi Amazon RDS đảm nhiệm cơ sở dữ liệu PostgreSQL được quản lý.

Amazon S3 hỗ trợ lưu trữ dữ liệu gốc và các bản lưu trữ phục vụ bàn giao hoặc khôi phục dữ liệu.

Amazon VPC và Security Groups kiểm soát kết nối mạng, hạn chế truy cập trực tiếp vào cơ sở dữ liệu từ Internet.

#### Lớp bảo mật và vận hành

AWS IAM quản lý quyền truy cập tài nguyên.

GitHub Actions hỗ trợ tự động hóa build và kiểm thử. OIDC cho phép workflow nhận thông tin xác thực AWS có thời hạn mà không cần lưu access key dài hạn.

AWS Systems Manager hỗ trợ quản lý và thực thi lệnh từ xa.

CloudWatch, SNS và AWS Budgets hỗ trợ giám sát tài nguyên, gửi thông báo và theo dõi chi phí.

### Các dịch vụ AWS sử dụng

| Dịch vụ | Mục đích | Lý do lựa chọn |
|---|---|---|
| Amazon EC2 | Hosting ứng dụng | Linh hoạt khi vận hành Docker |
| Amazon EBS | Lưu trữ ổ đĩa EC2 | Lưu trữ bền vững cho môi trường thực thi |
| Amazon RDS | Cơ sở dữ liệu PostgreSQL | Giảm công việc quản trị hạ tầng DB |
| Amazon S3 | Lưu trữ dữ liệu gốc | Tách lưu trữ khỏi tài nguyên compute |
| Amazon VPC | Cô lập mạng | Kiểm soát kết nối giữa tài nguyên |
| Security Groups | Kiểm soát truy cập mạng | Giới hạn cổng và nguồn truy cập |
| AWS IAM | Quản lý quyền | Áp dụng nguyên tắc đặc quyền tối thiểu |
| AWS STS | Thông tin xác thực tạm thời | Hỗ trợ GitHub OIDC |
| AWS Systems Manager | Quản lý EC2 | Hỗ trợ truy cập và thực thi lệnh từ xa |
| Amazon CloudWatch | Giám sát hạ tầng | Theo dõi chỉ số vận hành |
| Amazon SNS | Thông báo | Gửi cảnh báo hệ thống |
| AWS Budgets | Theo dõi chi phí | Hỗ trợ kiểm soát ngân sách |
| AWS Glue Data Catalog | Metadata của dữ liệu trên S3 | Đăng ký database và bảng phục vụ truy vấn SQL |
| Amazon Athena | Truy vấn SQL trực tiếp trên S3 | Phân tích snapshot dữ liệu mà không cần máy chủ phân tích riêng |

**Cập nhật ngày 21/12/2026:** Nhóm đã kiểm chứng luồng phân tích snapshot từ RDS sang S3, AWS Glue Data Catalog và Amazon Athena. Dữ liệu được xuất thủ công từ `marts.game_summary` (1.000 bản ghi); chưa triển khai crawler hay lịch đồng bộ tự động. Workflow triển khai chính vẫn dùng SSH; OIDC/SSM được kiểm thử riêng.

### 4. Kế hoạch triển khai kỹ thuật

#### Giai đoạn 1 – Thiết kế hệ thống

- Xác định yêu cầu và trách nhiệm của từng thành phần.
- Thiết kế cơ sở dữ liệu.
- Thống nhất hợp đồng API và dữ liệu.
- Lựa chọn dịch vụ AWS.
- Phân chia công việc trong nhóm.

#### Giai đoạn 2 – Phát triển

- Xây dựng Catalog và giao diện người dùng.
- Phát triển pipeline và mô hình chuyển đổi dữ liệu.
- Xây dựng API phân tích.
- Phát triển chức năng quản trị.
- Thiết lập xác thực và phân quyền.

#### Giai đoạn 3 – Tích hợp hệ thống

- Tích hợp các module độc lập.
- Xử lý xung đột cấu hình và dependency.
- Kiểm tra tính tương thích cơ sở dữ liệu.
- Thực hiện kiểm thử tự động.
- Chuẩn bị Docker image và cấu hình triển khai.
- Kiểm tra toàn bộ hệ thống tại môi trường local.

#### Giai đoạn 4 – Triển khai AWS

- Khởi tạo Amazon EC2 và Amazon RDS.
- Cấu hình mạng và Security Groups.
- Chuẩn bị Amazon S3 và IAM.
- Khởi tạo cơ sở dữ liệu bằng tập dữ liệu đã chuẩn bị.
- Triển khai các container ứng dụng.
- Kiểm tra truy cập website và kết nối backend.

#### Giai đoạn 5 – Bảo mật và vận hành

- Cấu hình AWS Systems Manager.
- Thiết lập GitHub OIDC.
- Kiểm tra thực thi lệnh dựa trên IAM Role.
- Cấu hình giám sát và thông báo chi phí.
- Ghi nhận giới hạn và hướng cải tiến.

### 5. Các mốc thực hiện

| Mốc | Nội dung | Sản phẩm bàn giao |
|---|---|---|
| M1 | Phân tích và thiết kế | Kiến trúc kỹ thuật |
| M2 | Phát triển module | Các thành phần chức năng |
| M3 | Tích hợp và kiểm thử | Ứng dụng chạy local |
| M4 | Triển khai AWS | Hệ thống demo trên cloud |
| M5 | Bảo mật và vận hành | Môi trường triển khai được kiểm chứng |
| M6 | Hoàn thiện tài liệu | Workshop và báo cáo đánh giá |

### 6. Dự toán ngân sách

Dự án được thiết kế trong phạm vi ngân sách AWS credits ban đầu khoảng 200 USD.

Để tối ưu chi phí, môi trường demo sử dụng EC2 cấu hình nhỏ và RDS Single-AZ thay vì triển khai kiến trúc có độ sẵn sàng cao trên nhiều Availability Zone.

| Tài nguyên | Cấu hình ban đầu | Yếu tố chi phí |
|---|---|---|
| EC2 | t3.small | Thời gian hoạt động |
| EBS | 30 GiB gp3 | Dung lượng ổ đĩa |
| RDS PostgreSQL | db.t4g.micro, Single-AZ | Thời gian hoạt động và lưu trữ |
| S3 | Dữ liệu gốc và lưu trữ | Dung lượng và request |
| CloudWatch | Metrics và alarms | Mức sử dụng dịch vụ |
| Public IPv4 | Truy cập ứng dụng | Thời gian cấp phát |
| Data Transfer | Lưu lượng ứng dụng | Dung lượng truyền tải |

Chi phí thực tế phụ thuộc vào AWS Region, cấu hình và mức sử dụng tài nguyên.

AWS Budgets hỗ trợ theo dõi ngân sách, nhưng thông báo ngân sách không đồng nghĩa với việc tự động ngăn chặn mọi chi phí phát sinh.

Các tài nguyên không còn sử dụng cần được dọn dẹp.

![Dự toán AWS Pricing Calculator](/images/gamepulse-aws-cost-estimate.png)

Dự toán hạ tầng cơ sở là **48,09 USD/tháng** trước ưu đãi, không phải hóa đơn thực tế. Các khoản phát sinh từ truy vấn Athena, Glue Data Catalog và mức sử dụng bổ sung chưa được đưa vào dự toán này.

### 7. Đánh giá rủi ro

| Rủi ro | Ảnh hưởng | Biện pháp giảm thiểu |
|---|---|---|
| Giới hạn API | Thu thập chậm hoặc thiếu dữ liệu | Rate limiting, retry và lịch chạy |
| Thay đổi cấu trúc nguồn | Lỗi chuyển đổi | Kiểm tra chất lượng dữ liệu |
| Lỗi kết nối DB | Gián đoạn ứng dụng | Kiểm tra mạng và health check |
| Truy cập trái phép | Sự cố bảo mật | IAM và Security Groups |
| Rò rỉ credential | Sử dụng tài nguyên trái phép | Credential tạm thời và quản lý secret |
| Thiếu tài nguyên | Suy giảm hiệu năng | Giám sát và kiểm soát workload |
| Chi phí ngoài dự kiến | Vượt ngân sách | AWS Budgets và dọn tài nguyên |
| Lỗi instance | Gián đoạn dịch vụ | Backup và hướng dẫn khôi phục |
| Thiếu dữ liệu lịch sử | Chỉ số phân tích chưa đầy đủ | Hiển thị trạng thái thiếu dữ liệu |

### 8. Kết quả mong đợi

- Ứng dụng web hỗ trợ tìm kiếm và so sánh trò chơi.
- Tập dữ liệu có cấu trúc của khoảng 1.000 trò chơi.
- Dashboard phân tích lượng người chơi, đánh giá và giá bán.
- Cơ sở dữ liệu PostgreSQL trên Amazon RDS.
- Hệ thống container được triển khai trên Amazon EC2.
- Kiểm soát truy cập bằng Security Groups và IAM.
- Quy trình build và kiểm thử tự động.
- Kiểm chứng tích hợp GitHub OIDC và Systems Manager.
- Khả năng giám sát hạ tầng và theo dõi chi phí.
- Tài liệu kỹ thuật phục vụ bảo trì và mở rộng.

### 9. Hướng phát triển

Kiến trúc ban đầu ưu tiên khả năng triển khai, tính ổn định và hiệu quả chi phí.

Trong tương lai, hệ thống có thể được nâng cấp:

- Phân phối và lưu đệm nội dung bằng Amazon CloudFront trong tương lai. HTTPS hiện đã được triển khai bằng Caddy và Let's Encrypt.
- Xác minh chứng chỉ TLS của cơ sở dữ liệu.
- Tách tài nguyên xử lý dữ liệu khỏi ứng dụng.
- Load Balancing và mở rộng nhiều instance.
- RDS Multi-AZ.
- Bổ sung nguồn dữ liệu và các chỉ số phân tích.
- Tự động hóa triển khai và rollback.

Việc mở rộng cần được đánh giá theo nhu cầu thực tế và ngân sách vận hành.
