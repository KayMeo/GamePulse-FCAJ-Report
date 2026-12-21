---
title: "Kiểm tra và đánh giá hệ thống"
date: 2026-12-19
weight: 7
chapter: false
pre: "<b>5.7. </b>"
---

## Mục tiêu

Xác minh chức năng, khả năng kết nối, bảo mật và trạng thái hoạt động của nền tảng GamePulse sau khi triển khai trên AWS.

Phần này đồng thời đánh giá chi phí hạ tầng, các hạn chế hiện tại và những hướng cải tiến trong tương lai.

## Bước 1: Kiểm tra khả năng truy cập ứng dụng

Mở trình duyệt và truy cập địa chỉ công cộng của GamePulse EC2 instance:

```text
https://pjgamepulse.duckdns.org
```

Kiểm tra các chức năng sau:

- Trang chủ GamePulse được tải thành công.
- Thông tin trò chơi được hiển thị.
- Người dùng có thể duyệt danh mục trò chơi hiện có.
- Frontend có thể giao tiếp với các backend service.

![Website GamePulse đã triển khai](/images/27-gamepulse-website.png)

Việc hiển thị thành công dữ liệu ứng dụng chứng minh khả năng tích hợp giữa frontend, Caddy Gateway, các backend service và Amazon RDS.

## Bước 2: Kiểm tra khả năng hoạt động của Backend API

Kết nối đến EC2 instance thông qua AWS Systems Manager Session Manager.

Thực hiện các lệnh sau để kiểm tra Catalog và Analytics service thông qua gateway:

```bash
curl -i https://pjgamepulse.duckdns.org/api/catalog/health

curl -i https://pjgamepulse.duckdns.org/api/analytics/health
```

Cả hai endpoint cần trả về HTTP 200.

![Kiểm tra trạng thái API của GamePulse](/images/28-api-health-check.png)

Kết quả phản hồi thành công xác nhận gateway có thể định tuyến yêu cầu đến các backend service nội bộ.

Các health check này xác minh khả năng hoạt động của service nhưng không thay thế cho quá trình kiểm thử toàn diện chức năng hoặc hiệu năng ứng dụng.

### Kiểm tra log và điều kiện lỗi

Có thể rà log gần nhất mà không thay đổi tài nguyên:

```bash
cd /home/ubuntu/Project-GamePulse
docker compose -f docker-compose.prod.yml --env-file .env.prod logs --tail=50 gateway catalog analytics
```

Kiểm tra lỗi kết nối database hoặc lỗi định tuyến. Trong triển khai thực tế, Catalog và Analytics trả về `status: ok`, `database: connected`. Với môi trường lab riêng, nếu DNS không trỏ đúng EC2 hoặc TCP 443 bị chặn thì HTTPS có thể thất bại; kiểm tra DNS, Security Group và log Caddy trước khi thay đổi cấu hình. Không chủ động làm gián đoạn hệ thống demo để kiểm thử lỗi.

## Bước 3: Kiểm tra hệ thống giám sát hạ tầng

Amazon CloudWatch được sử dụng để giám sát hạ tầng AWS và cung cấp thông tin về trạng thái vận hành.

Để kiểm tra các alarm đã cấu hình:

1. Truy cập Amazon CloudWatch Console.
2. Chọn **Alarms > All alarms**.
3. Kiểm tra danh sách alarm của GamePulse.
4. Xem trạng thái hiện tại và điều kiện kích hoạt cảnh báo.

![CloudWatch Alarm của GamePulse](/images/29-cloudwatch-alarms.png)

CloudWatch Alarm giúp quản trị viên phát hiện các vấn đề tiềm ẩn khi chỉ số giám sát vượt quá ngưỡng đã cấu hình.

Amazon SNS có thể gửi thông báo tương ứng với các alarm action đã được thiết lập.

AWS Budgets cũng được sử dụng để hỗ trợ theo dõi chi phí hạ tầng.

## Bước 4: Tổng hợp kết quả kiểm tra hệ thống

Bảng sau tổng hợp các hoạt động kiểm tra được thực hiện trong workshop.

| Thành phần | Nội dung kiểm tra | Kết quả |
|------------|-------------------|---------|
| Amazon EC2 | Trạng thái instance và hệ điều hành | Thành công |
| Amazon RDS | Kết nối và xác thực PostgreSQL | Thành công |
| Database | Schema và dữ liệu trò chơi đã khôi phục | Thành công |
| Docker Compose | Cấu hình production container | Thành công |
| Gateway | Khả năng truy cập ứng dụng công cộng | Thành công |
| Catalog API | Health endpoint | Thành công |
| Analytics API | Health endpoint | Thành công |
| Admin service | Trạng thái container | Thành công |
| EC2 IAM Role | Policy được gắn và quyền S3 giới hạn | Đã cấu hình |
| AWS Systems Manager | Managed node và truy cập Session Manager | Thành công |
| GitHub OIDC | Xác thực bằng thông tin AWS tạm thời | Thành công |
| SSM Run Command | Thực thi lệnh từ xa | Thành công |
| Amazon CloudWatch | Cấu hình cảnh báo hạ tầng | Đã cấu hình |
| Amazon Athena / AWS Glue Data Catalog | Truy vấn SQL dữ liệu snapshot trên S3 | Thành công (21/12/2026) |

Kết quả cho thấy các thành phần chính của ứng dụng GamePulse đã được tích hợp và triển khai thành công trên AWS.

## Bước 5: Đánh giá chi phí hạ tầng

Chi phí hạ tầng hàng tháng được ước tính bằng AWS Pricing Calculator tại khu vực Asia Pacific (Sydney).

![Chi phí AWS hàng tháng dự kiến của GamePulse](/images/gamepulse-aws-cost-estimate.png)

Bảng tổng hợp chi phí dự kiến:

| Tài nguyên AWS | Chi phí hàng tháng dự kiến |
|----------------|---------------------------:|
| Amazon EC2 và EBS | $22.15 |
| Amazon RDS và lưu trữ | $21.01 |
| Địa chỉ Public IPv4 | $3.65 |
| AWS Data Transfer | $1.14 |
| Amazon S3 | $0.13 |
| **Tổng chi phí hàng tháng dự kiến** | **$48.09** |

Chi phí được ước tính dựa trên khoảng 730 giờ hoạt động mỗi tháng.

Amazon EC2 và Amazon RDS chiếm phần lớn chi phí hạ tầng.

Việc lựa chọn instance class có chi phí thấp và triển khai cơ sở dữ liệu Single-AZ giúp xây dựng môi trường phù hợp với khối lượng công việc trình diễn hiện tại.

Đây là chi phí dự kiến dựa trên các giả định sử dụng tài nguyên, không phải hóa đơn AWS thực tế. Mức sử dụng bổ sung, giám sát, sao lưu, thuế hoặc các dịch vụ khác có thể ảnh hưởng đến chi phí cuối cùng.

Các giá trị hiển thị riêng lẻ có thể chênh lệch nhẹ so với tổng chi phí do quá trình làm tròn.

Dự toán này là baseline trước thử nghiệm Athena/Glue, chưa bao gồm chi phí phát sinh từ truy vấn hoặc metadata của hai dịch vụ bổ sung.

## Bước 6: Đánh giá bảo mật

Hệ thống GamePulse áp dụng một số biện pháp bảo mật:

- Kết nối Amazon RDS thông qua mạng riêng.
- Giới hạn kết nối giữa EC2 và RDS bằng Security Group.
- Sử dụng thông tin xác thực cơ sở dữ liệu riêng cho từng service.
- Giới hạn quyền truy cập file cấu hình production.
- Truy cập Amazon S3 thông qua IAM Role.
- Truy cập quản trị bằng AWS Systems Manager.
- Xác thực GitHub OIDC cho workflow kiểm thử riêng biệt.
- Sử dụng mạng nội bộ cho các backend container.
- HTTPS công khai, chuyển hướng HTTP sang HTTPS và HSTS thông qua Caddy.

Các biện pháp này tạo nền tảng bảo mật phù hợp với phạm vi hiện tại của dự án.

## Bước 7: Xác định các hạn chế hiện tại

Mặc dù hệ thống đã hoạt động, một số hạn chế vẫn còn tồn tại.

| Hạn chế | Mô tả |
|---------|-------|
| Một EC2 instance | Khả năng hoạt động của ứng dụng phụ thuộc vào một máy chủ |
| Single-AZ RDS | Cơ sở dữ liệu chưa hỗ trợ Multi-AZ failover |
| Xác minh chứng chỉ cơ sở dữ liệu | Yêu cầu kết nối mã hóa nhưng chưa bắt buộc xác minh đầy đủ chứng chỉ và hostname |
| Triển khai bằng SSH | Workflow triển khai chính vẫn sử dụng SSH |
| Thu thập dữ liệu tùy chọn | Data pipeline không được kích hoạt liên tục theo mặc định |
| Kiểm thử hiệu năng giới hạn | Chưa thực hiện kiểm thử tải ở quy mô lớn |

Các hạn chế này phản ánh phạm vi trình diễn và ngân sách hạ tầng hiện tại của dự án.

## Bước 8: Đề xuất hướng cải tiến

Các hướng cải tiến trong tương lai bao gồm:

- Sử dụng Load Balancer và bổ sung application instance.
- Đánh giá khả năng triển khai Amazon RDS Multi-AZ.
- Triển khai xác minh đầy đủ chứng chỉ PostgreSQL.
- Chuyển đổi workflow triển khai chính từ SSH sang OIDC và Systems Manager.
- Cải thiện quản lý thông tin xác thực tập trung bằng AWS Secrets Manager.
- Mở rộng khả năng giám sát CloudWatch và ghi log ứng dụng.
- Thực hiện kiểm thử tải và đánh giá năng lực xử lý của hệ thống.
- Tối ưu tài nguyên hạ tầng dựa trên mức sử dụng thực tế.

Các cải tiến cần được đánh giá dựa trên yêu cầu ứng dụng và ngân sách hạ tầng.

## Bước 9: Xác minh triển khai HTTPS

Ngày 21/12/2026, HTTPS đã được triển khai thành công bằng DuckDNS, Caddy và Let's Encrypt.

| Nội dung kiểm thử | Kết quả |
|---|---|
| Truy cập HTTPS công khai | 200 OK |
| Chuyển hướng HTTP sang HTTPS | 308 Permanent Redirect |
| Chứng chỉ TLS | Let's Encrypt – Cấp phát thành công |
| Catalog API | OK – Kết nối database thành công |
| Analytics API | OK – Kết nối database thành công |
| HSTS Security Header | Đã bật |
| Tự động gia hạn chứng chỉ | Đã cấu hình |

Website có thể truy cập tại [GamePulse](https://pjgamepulse.duckdns.org).

Giải pháp cung cấp kết nối công khai được mã hóa mà không cần bổ sung dịch vụ AWS hoặc đăng ký tên miền trả phí.

## Bước 10: Kiểm chứng tích hợp phân tích dữ liệu của nhóm

Ngày 21/12/2026, nhóm đã xuất 1.000 bản ghi từ `marts.game_summary` trong PostgreSQL thành CSV gồm 15 cột (98.582 byte) và tải lên S3 tại prefix `raw/athena/game_summary/`. Bảng `gamepulse_analytics.game_summary` được đăng ký trong AWS Glue Data Catalog và truy vấn bằng Amazon Athena. Kết quả truy vấn lưu ở prefix riêng `athena-results/`.

| Kiểm tra | Kết quả |
|---|---|
| Xuất CSV từ RDS | 1.000 bản ghi |
| Tải snapshot lên S3 | Thành công |
| Bảng metadata Glue | Đã tạo |
| Truy vấn Athena | Hai truy vấn top-10 thành công |

Đây là bản snapshot xuất thủ công, không phải kết nối Athena trực tiếp với RDS. Không có Glue crawler hay lịch làm mới dữ liệu tự động. Phần này ghi nhận tích hợp của toàn nhóm; workshop cá nhân tập trung vào EC2, RDS và IAM.

## Kết luận

Nền tảng GamePulse đã được triển khai và tích hợp thành công trên AWS.

Amazon EC2 cung cấp môi trường triển khai ứng dụng, Amazon RDS cung cấp cơ sở dữ liệu PostgreSQL được quản lý và Amazon S3 hỗ trợ lưu trữ dữ liệu thô cùng các file lưu trữ.

AWS IAM, Systems Manager, CloudWatch và GitHub OIDC cung cấp thêm khả năng bảo mật, quản lý và giám sát hệ thống.

Workshop minh họa quá trình triển khai ứng dụng trên nền tảng đám mây với sự cân bằng giữa chi phí hạ tầng, khả năng vận hành và bảo mật, đồng thời tạo nền tảng cho các cải tiến trong tương lai.