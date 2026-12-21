---
title: "Triển khai ứng dụng container trên AWS"
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## Giới thiệu

Containerization cung cấp phương pháp đóng gói và triển khai ứng dụng nhất quán giữa các môi trường. Bằng cách đóng gói mã nguồn, dependencies và môi trường chạy vào container image, nhóm phát triển có thể giảm sự khác biệt giữa môi trường kiểm thử và production.

Đối với các dự án quy mô nhỏ, Amazon EC2 kết hợp Docker Compose là một phương pháp triển khai thực tế mà không cần sử dụng hệ thống điều phối container phức tạp.

GamePulse áp dụng kiến trúc này để vận hành ứng dụng web gồm nhiều backend service, frontend và reverse proxy. Container image được build bằng GitHub Actions, lưu trữ trên GitHub Container Registry (GHCR) và triển khai tới EC2.

Bài viết trình bày kiến trúc container, cấu hình triển khai, quy trình tự động hóa, kiểm tra vận hành và những hạn chế của hệ thống.


**Phạm vi xác minh:** `deploy.yml` định nghĩa build/push GHCR và triển khai SSH. Môi trường trình diễn chạy các image đã chuẩn bị trên EC2; không khẳng định toàn bộ workflow build/push/deploy đã chạy end-to-end thành công. OIDC/SSM được kiểm thử bằng workflow riêng.

## 1. Kiến trúc triển khai

Ứng dụng GamePulse bao gồm:

- **Vue.js và Vite:** Frontend công khai và giao diện quản trị.
- **TypeScript và Express:** Các backend service Catalog, Analytics và Admin.
- **Caddy:** Reverse proxy và phục vụ frontend tĩnh.
- **Docker Compose:** Quản lý vòng đời và cấu hình container.
- **GHCR:** Container image registry.
- **Amazon EC2:** Máy chủ chạy ứng dụng production.
- **Amazon RDS:** Database PostgreSQL được tách khỏi các application container.

Môi trường production sử dụng:

| Tài nguyên | Cấu hình |
|---|---|
| AWS Region | ap-southeast-2 |
| EC2 instance | t3.small |
| Hệ điều hành | Ubuntu 24.04 LTS |
| EBS storage | 30 GiB |
| Swap | 2 GiB |
| Database | Amazon RDS PostgreSQL 18.4 |
| Triển khai | Docker Compose |

EC2 chạy các application service, còn PostgreSQL hoạt động độc lập trên Amazon RDS.

```text
                  Internet
                     |
              HTTPS (443)
                     |
                 Amazon EC2
                     |
                Caddy Gateway
                     |
          +----------+----------+
          |          |          |
       Catalog    Analytics    Admin
          |          |          |
          +----------+----------+
                     |
                Amazon RDS
                 PostgreSQL
```

Gateway đóng vai trò điểm truy cập ứng dụng. Các backend service không công khai trực tiếp cổng riêng ra Internet.

![Kiến trúc triển khai GamePulse trên AWS](/images/gamepulse-aws-architecture.png)

## 2. Quản lý Container Image

GamePulse sử dụng Docker image để đóng gói từng backend service và gateway.

Workflow production build và xuất bản các image:

```text
gamepulse-gateway
gamepulse-catalog
gamepulse-analytics
gamepulse-admin
gamepulse-pipeline
```

Image được đẩy lên GHCR bằng credentials có phạm vi sử dụng trong GitHub Actions.

Workflow sử dụng các Docker action như:

```yaml
- uses: docker/login-action@v3
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}
```

Job build được cấp quyền xuất bản package.

Các image được tạo dựa trên Dockerfile tương ứng trong repository GamePulse.

Việc sử dụng registry giúp tách môi trường build khỏi máy chủ EC2. EC2 chỉ cần tải image đã được chuẩn bị thay vì phải build toàn bộ ứng dụng ngay trên production server.

Workflow hiện sử dụng image tag `latest`. Để kiểm soát phiên bản tốt hơn, nên dùng immutable version tag hoặc image digest nhằm hỗ trợ triển khai và rollback nhất quán.

## 3. Cấu hình Docker Compose

File triển khai production nằm tại:

```text
Project-GamePulse/docker-compose.prod.yml
```

File định nghĩa các service gateway, Catalog, Analytics, Admin và pipeline tùy chọn.

Các backend service giao tiếp thông qua mạng nội bộ của Docker.

Ví dụ, Caddy có thể chuyển tiếp request đến:

```text
catalog:3001
analytics:3002
admin:3003
```

Các tên này được phân giải trong Compose network.

Backend container nhận thông tin kết nối database và cấu hình service thông qua environment variables.

Thông tin production nhạy cảm được lưu riêng, không ghi trực tiếp vào Compose file đã commit.

### Bảo mật container

Cấu hình GamePulse sử dụng một số giới hạn runtime cho backend container:

```yaml
read_only: true

cap_drop:
  - ALL

security_opt:
  - no-new-privileges:true
```

Các thiết lập này giảm khả năng thay đổi filesystem và loại bỏ những đặc quyền container không cần thiết.

Tuy nhiên, chúng không có nghĩa là container được cô lập tuyệt đối hoặc hoàn toàn không có lỗ hổng.

Các backend service còn sử dụng HTTP health check. Ví dụ:

```yaml
healthcheck:
  test:
    - CMD
    - node
    - -e
    - "fetch('http://127.0.0.1:3001/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"
  interval: 15s
  timeout: 5s
  retries: 3
```

Health check cho phép Docker Compose đánh giá service có phản hồi thành công hay không.

## 4. Reverse Proxy với Caddy

Caddy là gateway công khai của GamePulse.

Nó đảm nhiệm hai chức năng chính:

1. Phục vụ frontend application đã build.
2. Điều hướng API request tới backend container tương ứng.

Cấu hình production sử dụng path-based routing:

```caddyfile
handle_path /api/catalog/* {
    reverse_proxy catalog:3001
}

handle_path /api/analytics/* {
    reverse_proxy analytics:3002
}

handle_path /api/admin/* {
    reverse_proxy admin:3003
}
```

Directive `handle_path` loại bỏ phần prefix đã khớp trước khi chuyển tiếp request.

Caddy còn phục vụ public frontend và Admin UI từ các file được đóng gói trong gateway image.

Thiết kế này tránh việc công khai từng backend service port ra Internet.

Ngày 21/12/2026, HTTPS đã được triển khai thành công bằng DuckDNS, Caddy và Let's Encrypt. Tên miền DuckDNS được trỏ về địa chỉ IPv4 công khai của EC2 instance.

Caddy tự động cấp phát, quản lý chứng chỉ TLS và chuyển hướng các yêu cầu HTTP sang HTTPS. Website production có thể truy cập tại https://pjgamepulse.duckdns.org.

Kết quả kiểm thử công khai xác nhận HTTPS trả về mã 200, HTTP chuyển hướng với mã 308 và các API Catalog, Analytics kết nối thành công.

## 5. Quy trình triển khai production

Workflow deployment GamePulse được kích hoạt thủ công thông qua GitHub Actions.

Sau khi các CI workflow thành công, deployment job build và push container image lên GHCR.

Phương pháp triển khai từ xa hiện tại sử dụng SSH để kết nối EC2.

Trên EC2, quy trình cập nhật repository và thực thi Docker Compose.

Lệnh triển khai chính:

```bash
docker compose \
  -f docker-compose.prod.yml \
  --env-file .env.prod \
  pull
```

Lệnh này tải về các container image đã cấu hình.

Sau đó các service được khởi động hoặc cập nhật bằng:

```bash
docker compose \
  -f docker-compose.prod.yml \
  --env-file .env.prod \
  up -d --remove-orphans --wait
```

Tham số `-d` chạy container ở detached mode.

`--remove-orphans` xóa container không còn thuộc các service đang được định nghĩa trong cấu hình Compose hiện hành.

`--wait` đợi service đạt trạng thái running hoặc healthy theo điều kiện phù hợp.

Các bước kiểm tra này giúp phát hiện lỗi khởi động ban đầu, nhưng không thể đảm bảo ứng dụng sẽ hoạt động ổn định trong thời gian dài.

### Data Collection tùy chọn

Data pipeline được khai báo trong Docker Compose profile riêng:

```yaml
profiles: ["collection"]
```

Vì vậy, collection workload không tự động chạy khi khởi động các application service mặc định.

Sự tách biệt này quan trọng vì thu thập dữ liệu có thể tiêu tốn external API quota và tài nguyên database.

Việc đã có pipeline image không đồng nghĩa với data collection đang chạy liên tục trên AWS.

## 6. Kiểm tra vận hành

Sau deployment, cần kiểm tra trạng thái container runtime.

Lệnh hữu ích:

```bash
docker compose \
  -f docker-compose.prod.yml \
  --env-file .env.prod \
  ps
```

Kết quả mong đợi là gateway, Catalog, Analytics và Admin đều đang chạy.

Để xem application logs:

```bash
docker compose \
  -f docker-compose.prod.yml \
  --env-file .env.prod \
  logs --tail=100
```

Cần kiểm tra HTTP endpoint để xác minh cả service availability lẫn gateway routing.

Ví dụ:

```bash
curl -i https://pjgamepulse.duckdns.org/api/catalog/health

curl -i https://pjgamepulse.duckdns.org/api/analytics/health
```


HTTP 200 cho biết endpoint đang phản hồi thành công. Tuy nhiên, cần thêm functional test để xác nhận toàn bộ chức năng hoạt động chính xác.

GamePulse đã xác minh ứng dụng công khai có thể truy cập và health endpoint của Catalog và Analytics phản hồi thành công trên AWS.

Production database đã có 1.000 bản ghi trò chơi được khôi phục.

Các container gateway, Catalog, Analytics và Admin cũng đã được xác nhận đang chạy.

![Trạng thái Docker Compose services](/images/18-running-containers.png)

![Website và API endpoint hoạt động thành công](/images/27-gamepulse-website.png)

![Kiểm tra API](/images/28-api-health-check.png)

## 7. Monitoring và kiểm soát vận hành

Container health check chỉ là một phần của quá trình monitoring.

Môi trường AWS của GamePulse còn sử dụng CloudWatch alarms, Amazon SNS notifications và AWS Budgets.

Các dịch vụ giải quyết những nhu cầu khác nhau:

- **CloudWatch:** Theo dõi các infrastructure metrics và điều kiện cảnh báo đã cấu hình.
- **SNS:** Phân phối thông báo từ các dịch vụ AWS được cấu hình.
- **AWS Budgets:** Hỗ trợ theo dõi chi phí AWS theo ngưỡng ngân sách.

Monitoring không tự động đồng nghĩa với recovery. Ngưỡng cảnh báo, khả năng nhận thông báo, quy trình xử lý sự cố và khôi phục backup vẫn cần được đánh giá riêng.

Đối với triển khai trên EC2, các chỉ số cần quan tâm gồm CPU utilization, instance status checks, dung lượng lưu trữ, khả năng truy cập ứng dụng và tình trạng database.

## 8. Hạn chế và hướng cải tiến

Hệ thống GamePulse hiện tại cung cấp mô hình triển khai hoạt động và tương đối gọn nhẹ cho dự án học tập.

Tuy nhiên, vẫn tồn tại một số hạn chế.

### Kiến trúc một EC2

Toàn bộ application container chạy trên một EC2 instance.

Nếu instance gặp sự cố, cả gateway và backend service có thể mất khả năng phục vụ.

Chưa có cơ chế multi-instance failover được xác minh.

### Database Single-AZ

Production RDS sử dụng Single-AZ và không có cơ chế tự động failover Multi-AZ.

### HTTPS và DNS


Mặc dù việc kích hoạt CloudFront bị giới hạn bởi AWS account, HTTPS công khai đã được triển khai thành công bằng Caddy, DuckDNS và Let's Encrypt mà không cần bổ sung dịch vụ AWS.

### Khả năng tái lập deployment

Workflow hiện sử dụng image tag `latest`, có thể thay đổi theo thời gian.

Sử dụng immutable image digest và quy trình rollback được tài liệu hóa sẽ giúp triển khai an toàn hơn.

### Xác thực khi triển khai

Workflow production vẫn sử dụng SSH.

GitHub OIDC và SSM remote execution đã được kiểm thử thành công trong workflow riêng, tạo nền tảng để chuyển đổi trong tương lai.

## 9. Kết luận

GamePulse minh họa cách kết hợp Docker Compose và Amazon EC2 để triển khai ứng dụng web đa dịch vụ trên AWS.

Kiến trúc tách application container khỏi database, sử dụng reverse proxy làm điểm truy cập công khai duy nhất và tích hợp GitHub Actions với GHCR để phân phối container image.

Quá trình kiểm tra cho thấy các application service chính và public endpoint đã hoạt động.

Đồng thời, dự án cho thấy sự khác biệt giữa một hệ thống demo triển khai thành công và một hệ thống production có tính sẵn sàng cao.

Các cải tiến tiếp theo nên tập trung vào bảo mật deployment, immutable release, kiểm tra khôi phục database và khả năng sẵn sàng của hạ tầng.

## Tài liệu tham khảo

1. [Docker – Compose Documentation](https://docs.docker.com/compose/)
2. [Docker – Using Profiles](https://docs.docker.com/compose/how-tos/profiles/)
3. [AWS – Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)
4. [GitHub Docs – Working with GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
5. [GamePulse – Production Docker Compose](https://github.com/KayMeo/Project-GamePulse/blob/main/Project-GamePulse/docker-compose.prod.yml)
6. [GamePulse – Caddy Configuration](https://github.com/KayMeo/Project-GamePulse/blob/main/Project-GamePulse/gateway/Caddyfile)
