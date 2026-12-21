---
title: "Amazon RDS và cô lập mạng"
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## Giới thiệu

Một cơ sở dữ liệu production không nên được công khai trên Internet chỉ vì ứng dụng web cần truy cập dữ liệu. Trên AWS, Amazon Virtual Private Cloud (VPC), Amazon RDS và Security Groups cung cấp các cơ chế để tách biệt những dịch vụ công khai với hạ tầng dữ liệu nội bộ.

Trong dự án GamePulse, PostgreSQL lưu trữ thông tin trò chơi, lịch sử giá, dữ liệu phân tích và dữ liệu quản trị ứng dụng. Các backend service chạy trên Amazon EC2 truy cập cơ sở dữ liệu, trong khi người dùng tương tác với hệ thống thông qua web gateway công khai.

Bài viết trình bày cách GamePulse áp dụng cơ chế cô lập mạng bằng Amazon RDS for PostgreSQL, kết nối database riêng tư, Security Groups và mã hóa đường truyền.

## 1. Kiến trúc hạ tầng

GamePulse được triển khai trên AWS tại Region Sydney (`ap-southeast-2`).

Các thành phần hạ tầng chính bao gồm:

- **Amazon EC2:** Chạy các application container và Caddy reverse proxy.
- **Amazon RDS:** Cung cấp dịch vụ PostgreSQL được AWS quản lý.
- **Amazon VPC:** Thiết lập ranh giới mạng cho các tài nguyên.
- **Security Groups:** Kiểm soát lưu lượng mạng được phép truy cập.
- **AWS IAM:** Quản lý quyền sử dụng dịch vụ AWS, độc lập với cơ chế xác thực PostgreSQL.

Môi trường triển khai sử dụng EC2 `t3.small` với Ubuntu 24.04 LTS và RDS PostgreSQL 18.4 `db.t4g.micro` theo mô hình Single-AZ.

Application gateway được phép truy cập từ Internet, trong khi RDS được cấu hình không cho phép truy cập công khai.

### Luồng kết nối mạng

```text
                 Internet
                    |
                 HTTPS :443 (HTTP :80 redirects)
                    |
               Amazon EC2
              Caddy Gateway
                    |
          +---------+---------+
          |         |         |
       Catalog   Analytics   Admin
          |         |         |
          +---------+---------+
                    |
             PostgreSQL :5432
                    |
               Amazon RDS
           (Kết nối riêng tư)
```

Chỉ gateway cần tiếp nhận lưu lượng ứng dụng từ Internet. Các backend service kết nối đến PostgreSQL thông qua hệ thống mạng VPC.

![Sơ đồ kiến trúc AWS thể hiện EC2 công khai và RDS kết nối riêng tư](/images/gamepulse-aws-architecture.png)

## 2. Cô lập mạng với Amazon VPC

Amazon VPC cung cấp một môi trường mạng được cô lập về mặt logic, cho phép tài nguyên AWS giao tiếp bằng địa chỉ IP riêng.

Đối với GamePulse, yêu cầu bảo mật quan trọng là không cho phép các máy khách bất kỳ trên Internet truy cập trực tiếp vào cơ sở dữ liệu.

Amazon RDS hỗ trợ yêu cầu này thông qua cấu hình:

```text
Publicly accessible: No
```

Khi tắt khả năng truy cập công khai, RDS không cung cấp endpoint database có thể kết nối trực tiếp từ Internet. Các ứng dụng muốn truy cập phải có đường truyền mạng hợp lệ đến endpoint riêng tư.

EC2 và RDS hoạt động trong môi trường mạng VPC tương thích, cho phép backend service kết nối PostgreSQL mà không cần công khai cổng 5432.

Tuy nhiên, việc tắt public accessibility không đồng nghĩa với bảo mật tuyệt đối. Security Group, thông tin xác thực database, định tuyến mạng và mã hóa đường truyền vẫn cần được cấu hình chính xác.

## 3. Cấu hình Security Groups

Security Groups hoạt động như tường lửa ảo có trạng thái, kiểm soát lưu lượng truy cập tới các tài nguyên AWS được hỗ trợ.

Trong GamePulse, có hai nhóm quy tắc mạng chính.

### Security Group của EC2

Security Group của EC2 cho phép người dùng truy cập ứng dụng thông qua gateway.

| Giao thức | Cổng | Nguồn | Mục đích |
|---|---|---|---|
| TCP | 80 | 0.0.0.0/0 | Chuyển hướng HTTP / xác thực ACME |
| TCP | 443 | 0.0.0.0/0 | Truy cập HTTPS công khai |
| TCP | 22 | IP quản trị được giới hạn, nếu cần SSH | Quản trị máy chủ |

Không nên mở SSH cho toàn bộ Internet trong thời gian dài. AWS Systems Manager Session Manager cung cấp một phương án quản trị không yêu cầu mở cổng SSH inbound.

### Security Group của RDS

Security Group của RDS cho phép kết nối PostgreSQL từ Security Group của máy EC2 chạy ứng dụng.

| Giao thức | Cổng | Nguồn | Mục đích |
|---|---|---|---|
| TCP | 5432 | EC2 Security Group | Kết nối cơ sở dữ liệu |

Việc sử dụng Security Group làm nguồn truy cập tốt hơn so với mở một dải IP công khai quá rộng, bởi quy tắc xác định rõ tài nguyên ứng dụng được tin cậy.

Không nên sử dụng cấu hình:

```text
PostgreSQL TCP 5432
Source: 0.0.0.0/0
```

Quy tắc này cho phép các nguồn có khả năng kết nối mạng tiếp cận database, tùy thuộc vào các lớp bảo vệ và xác thực còn lại.

![Inbound rules của EC2 Security Group](/images/04-ec2-security-group.png)

Ảnh ghi nhận cấu hình ban đầu, trước khi bổ sung HTTPS ngày 21/12/2026.

![RDS Security Group chỉ cho phép TCP 5432 từ EC2 Security Group](/images/05-rds-security-group.png)

## 4. Kết nối PostgreSQL riêng tư

GamePulse sử dụng Amazon RDS for PostgreSQL thay vì vận hành PostgreSQL production trong Docker container.

Thiết kế này tách việc lưu trữ dữ liệu khỏi môi trường chạy ứng dụng, đồng thời giảm công việc trực tiếp liên quan đến cài đặt và quản trị PostgreSQL server.

Cấu hình database:

| Thành phần | Giá trị |
|---|---|
| Database engine | PostgreSQL |
| Phiên bản | 18.4 |
| Instance class | db.t4g.micro |
| Deployment | Single-AZ |
| Region | ap-southeast-2 |
| Public accessibility | Disabled |
| Connection port | 5432 |

Các backend container nhận chuỗi kết nối database thông qua cấu hình môi trường production.

Ví dụ:

```text
postgresql://SERVICE_USER:PASSWORD@RDS_ENDPOINT:5432/gamepulse?sslmode=require
```

Không đưa mật khẩu thật, chuỗi kết nối chứa thông tin nhạy cảm hoặc khóa truy cập lên GitHub hay các ảnh minh họa công khai.

GamePulse sử dụng cấu hình kết nối database riêng cho Catalog, Analytics, Admin và data pipeline tùy chọn, hỗ trợ phân chia trách nhiệm và quyền truy cập dữ liệu.

## 5. Mã hóa dữ liệu trên đường truyền

Kết nối riêng tư và kết nối được mã hóa giải quyết hai vấn đề bảo mật khác nhau.

Private RDS endpoint giới hạn các đường mạng có thể truy cập database. TLS bảo vệ dữ liệu khi được truyền qua những đường mạng đó.

Amazon RDS for PostgreSQL hỗ trợ kết nối cơ sở dữ liệu được mã hóa bằng SSL/TLS.

GamePulse hiện sử dụng kết nối PostgreSQL có mã hóa đường truyền. Tuy nhiên, quá trình kiểm tra nghiêm ngặt chứng chỉ CA của máy chủ chưa được áp dụng đồng nhất trong toàn bộ cấu hình ứng dụng.

Đây là giải pháp tương thích tạm thời, không phải cấu hình bảo mật production được khuyến nghị.

Một cấu hình tốt hơn cần xác thực chứng chỉ máy chủ RDS bằng AWS RDS CA bundle phù hợp, kết hợp chế độ PostgreSQL client như:

```text
sslmode=verify-full
```

Việc triển khai yêu cầu thư viện PostgreSQL client hỗ trợ cấu hình TLS tương ứng và tin cậy CA phù hợp.

Mã hóa nhưng không xác minh chặt chẽ danh tính máy chủ có mức bảo vệ thấp hơn kết nối TLS được xác thực đầy đủ, đặc biệt trước nguy cơ giả mạo endpoint.

## 6. Kiểm tra và xác minh

Khả năng cô lập mạng và truy cập database cần được xác minh thực tế thay vì chỉ dựa trên thiết lập.

Các bước kiểm tra vận hành của GamePulse bao gồm:

1. Xác nhận RDS ở trạng thái `Available`.
2. Kiểm tra public accessibility đã được tắt.
3. Kiểm tra inbound rules của RDS Security Group.
4. Xác nhận application container có thể kết nối PostgreSQL.
5. Kiểm tra health endpoint của Catalog và Analytics.
6. Xác nhận ứng dụng truy vấn được dữ liệu trong production database đã khôi phục.

Database production của GamePulse đã được khôi phục với 1.000 bản ghi trò chơi. Ứng dụng triển khai trên AWS có thể truy cập dữ liệu thông qua các backend service.

Kết quả cho thấy ứng dụng vẫn có thể hoạt động bình thường mà không cần công khai kết nối RDS ra Internet.

![Connectivity & security của RDS](/images/14-rds-connectivity.png)

![Health check hoặc truy vấn database thành công, đã che thông tin nhạy cảm](/images/16-rds-data-verification.png)

## 7. Hạn chế và bài học

Môi trường GamePulse phù hợp với mục tiêu học tập và demo có kiểm soát, nhưng không nên được xem là kiến trúc production có tính sẵn sàng cao.

Một số hạn chế:

- RDS Single-AZ không cung cấp khả năng failover Multi-AZ.
- Một EC2 duy nhất là điểm rủi ro về tính sẵn sàng của ứng dụng.
- Chưa thực hiện xác minh đầy đủ chứng chỉ máy chủ PostgreSQL.
- Cô lập mạng không thay thế được quản lý database role, monitoring, xác minh backup hoặc bảo mật ứng dụng.

Bài học quan trọng nhất là bảo mật database cần nhiều lớp kiểm soát độc lập.

VPC cung cấp kết nối mạng riêng tư, Security Groups giới hạn lưu lượng, PostgreSQL credentials quản lý quyền truy cập dữ liệu và TLS bảo vệ thông tin trên đường truyền.

Khi được kết hợp đúng cách, những thành phần này tạo nên nền tảng bảo mật thiết thực cho ứng dụng sử dụng cơ sở dữ liệu trên AWS.

## Tài liệu tham khảo

1. [AWS – Working with a DB instance in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)
2. [AWS – Controlling access with Security Groups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.RDSSecurityGroups.html)
3. [AWS – Using SSL with a PostgreSQL DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL.Concepts.General.SSL.html)
4. [GamePulse GitHub Repository](https://github.com/KayMeo/Project-GamePulse)
