---
title: "Dọn dẹp tài nguyên"
date: 2026-12-19
weight: 8
chapter: false
pre: "<b>5.8. </b>"
---

## Tổng quan

Các tài nguyên AWS có thể tiếp tục phát sinh chi phí ngay cả khi không còn được sử dụng thường xuyên.

Sau khi hoàn thành workshop, những tài nguyên không còn cần thiết nên được giải phóng nhằm tránh phát sinh chi phí hạ tầng không mong muốn.

Các hướng dẫn sau mô tả quy trình dọn dẹp tài nguyên dành cho môi trường workshop GamePulse.

{{% notice warning %}}
Môi trường GamePulse hiện vẫn được duy trì để phục vụ trình diễn và đánh giá dự án. Không thực hiện các bước xóa tài nguyên sau đây khi ứng dụng vẫn còn cần được sử dụng.

Việc xóa tài nguyên có thể làm mất vĩnh viễn dữ liệu ứng dụng, bản ghi cơ sở dữ liệu và cấu hình hạ tầng.
{{% /notice %}}

## Bước 1: Sao lưu dữ liệu quan trọng

Trước khi xóa bất kỳ tài nguyên nào:

- Sao lưu cơ sở dữ liệu PostgreSQL.
- Lưu trữ các Amazon S3 object cần thiết.
- Giữ lại mã nguồn ứng dụng và cấu hình triển khai.
- Lưu trữ an toàn các tài liệu vận hành cần thiết.
- Xác minh khả năng khôi phục dữ liệu từ bản sao lưu.

Không đưa mật khẩu production hoặc thông tin xác thực vào các bản sao lưu có thể truy cập công cộng.

## Bước 2: Vô hiệu hóa triển khai tự động

Truy cập GamePulse GitHub Repository và kiểm tra các deployment workflow.

Vô hiệu hóa những workflow hoặc scheduled job có thể tiếp tục triển khai ứng dụng hoặc truy cập tài nguyên AWS sau khi dọn dẹp.

Xóa các deployment secret không còn cần thiết.

Thao tác này giúp ngăn các quy trình tự động tiếp tục tương tác với hạ tầng đã bị xóa.

## Bước 3: Dừng các container ứng dụng

Kết nối đến EC2 instance và truy cập thư mục ứng dụng:

```bash
cd /home/ubuntu/Project-GamePulse
```

Dừng và loại bỏ các container ứng dụng:

```bash
docker compose -f docker-compose.prod.yml \
  --env-file .env.prod down
```

Lệnh này dừng và loại bỏ các container ứng dụng cùng mạng mặc định được Docker Compose quản lý.

Các named volume vẫn được giữ lại nếu không yêu cầu xóa volume.

Việc dừng container ứng dụng không làm ngừng chi phí hạ tầng Amazon EC2.

## Bước 4: Xóa EC2 instance

1. Truy cập Amazon EC2 Console.
2. Chọn **Instances**.
3. Chọn EC2 instance của GamePulse.
4. Xác minh toàn bộ dữ liệu cần thiết đã được sao lưu.
5. Vô hiệu hóa termination protection nếu đang được kích hoạt.
6. Chọn **Instance state > Terminate instance**.
7. Xác nhận thao tác xóa.

Sau khi xóa instance, kiểm tra các tài nguyên sau:

- EBS volume không còn được liên kết.
- EBS snapshot không còn cần thiết.
- Elastic IP không còn sử dụng, nếu đã được cấp phát.

Chỉ xóa hoặc giải phóng các tài nguyên khi chúng không còn cần thiết.

Các tài nguyên lưu trữ được giữ lại và địa chỉ Public IPv4 đã cấp phát vẫn có thể tiếp tục phát sinh chi phí.

## Bước 5: Xóa cơ sở dữ liệu Amazon RDS

1. Truy cập Amazon RDS Console.
2. Chọn **Databases**.
3. Chọn `gamepulse-db`.
4. Vô hiệu hóa deletion protection nếu đang được kích hoạt.
5. Chọn **Actions > Delete**.
6. Tạo final snapshot nếu cần lưu trữ cơ sở dữ liệu.
7. Xác nhận thao tác xóa.

Xác minh cơ sở dữ liệu đã được xóa thành công.

Kiểm tra các manual snapshot và automated backup được giữ lại vì những tài nguyên này có thể tiếp tục phát sinh chi phí lưu trữ.

Chỉ xóa các bản sao lưu sau khi xác nhận chúng không còn cần thiết.

### Dọn dữ liệu phân tích bổ sung

Nếu không còn cần môi trường Athena, lưu kết quả cần giữ rồi xóa bảng `game_summary` và database `gamepulse_analytics` trong Glue Data Catalog nếu chỉ dành cho dự án. Kiểm tra workgroup riêng của dự án (nếu có) và các object kết quả trong `athena-results/`. Xóa catalog metadata không tự động xóa dữ liệu S3. Không xóa catalog hoặc workgroup dùng chung.

## Bước 6: Dọn dẹp Amazon S3

1. Truy cập Amazon S3 Console.
2. Chọn bucket dành riêng cho GamePulse.
3. Sao lưu toàn bộ object cần thiết.
4. Làm trống bucket nếu dữ liệu không còn cần sử dụng.
5. Xóa bucket.

Nếu bucket versioning được kích hoạt, cần đảm bảo các object version và delete marker không còn cần thiết cũng được loại bỏ.

Kiểm tra các multipart upload chưa hoàn thành và những tài nguyên lưu trữ còn tồn tại trước khi kết thúc quá trình dọn dẹp.

Không xóa bucket hoặc object được sử dụng chung với các ứng dụng khác.

## Bước 7: Xóa tài nguyên giám sát

Kiểm tra các tài nguyên giám sát được tạo cho GamePulse:

- Amazon CloudWatch Alarm.
- Amazon CloudWatch Log Group.
- Amazon SNS Topic và Subscription.
- AWS Budgets dành riêng cho dự án.

Chỉ xóa các tài nguyên dành riêng cho môi trường GamePulse không còn hoạt động.

Các tài nguyên giám sát dùng chung và ngân sách kiểm soát chi phí toàn bộ AWS Account nên được giữ lại.

## Bước 8: Dọn dẹp tài nguyên IAM

Sau khi xác nhận ứng dụng và các workflow tự động không còn cần truy cập AWS:

1. Xóa EC2 IAM Role và instance profile tương ứng của GamePulse.
2. Xóa IAM Role dành cho GitHub Actions.
3. Gỡ liên kết và xóa các customer-managed IAM Policy không còn sử dụng.
4. Xóa thông tin xác thực triển khai GitHub không còn cần thiết.

Chỉ xóa GitHub OIDC Identity Provider nếu không còn IAM Role hoặc dự án khác phụ thuộc vào provider này.

Không xóa các AWS-managed IAM Policy.

## Bước 9: Dọn dẹp tài nguyên mạng

Kiểm tra các tài nguyên mạng liên quan đến GamePulse:

- Security Group của ứng dụng.
- Security Group của cơ sở dữ liệu.
- DB Subnet Group.
- Custom Route Table.
- Subnet dành riêng cho dự án.
- Internet Gateway và VPC dành riêng cho dự án, nếu có.

Chỉ xóa các tài nguyên được tạo riêng cho workshop và không còn được sử dụng bởi dịch vụ khác.

Không xóa Default VPC hoặc hạ tầng mạng dùng chung.

Một số tài nguyên mạng chỉ có thể được xóa sau khi các tài nguyên phụ thuộc đã được loại bỏ.

## Bước 10: Kiểm tra chi phí AWS còn lại

Truy cập **AWS Billing and Cost Management**.

Kiểm tra các thông tin sau:

- Mức sử dụng dịch vụ AWS hiện tại.
- Các tài nguyên EC2 và EBS còn tồn tại.
- RDS backup và snapshot còn được lưu trữ.
- Dung lượng lưu trữ Amazon S3.
- Các địa chỉ Public IPv4 đã cấp phát.
- Tài nguyên giám sát và các tài nguyên khác được giữ lại.

Thông tin chi phí có thể cần thời gian để phản ánh những thay đổi tài nguyên gần nhất.

Tiếp tục kiểm tra Billing Dashboard cho đến khi các khoản chi phí định kỳ ngoài mong muốn đã được xác định và xử lý.

## Danh sách kiểm tra dọn dẹp

| Tài nguyên | Thao tác dọn dẹp |
|------------|------------------|
| Docker container | Dừng và loại bỏ |
| Amazon EC2 | Xóa instance |
| Amazon EBS | Kiểm tra và xóa volume, snapshot không sử dụng |
| Amazon RDS | Xóa cơ sở dữ liệu sau khi sao lưu |
| RDS snapshot | Giữ lại hoặc xóa theo yêu cầu sao lưu |
| Amazon S3 | Sao lưu, làm trống và xóa bucket dành riêng |
| Athena / Glue Data Catalog | Lưu kết quả cần thiết, xóa metadata riêng và dữ liệu kết quả không dùng |
| Public IPv4 | Giải phóng địa chỉ đã cấp phát không sử dụng |
| CloudWatch | Xóa alarm và log không còn cần thiết |
| Amazon SNS | Xóa topic và subscription dành riêng |
| AWS Budgets | Kiểm tra ngân sách dành riêng cho dự án |
| IAM Role và Policy | Xóa tài nguyên riêng của dự án không còn sử dụng |
| GitHub OIDC | Chỉ xóa khi không còn dự án khác phụ thuộc |
| Networking | Xóa tài nguyên mạng dành riêng không sử dụng |
| AWS Billing | Xác minh mức sử dụng và chi phí còn lại |

## Kết luận

Dọn dẹp tài nguyên đúng cách là một phần quan trọng trong quá trình quản lý hạ tầng AWS.

Việc loại bỏ các tài nguyên không còn sử dụng giúp kiểm soát chi phí đám mây, giảm rủi ro bảo mật không cần thiết và duy trì môi trường AWS có tổ chức.

Đối với dự án GamePulse hiện tại, môi trường triển khai vẫn được duy trì để phục vụ trình diễn và đánh giá. Quy trình dọn dẹp được ghi lại để sử dụng trong tương lai khi hạ tầng không còn cần thiết.