---
title: "Triển khai và kiểm tra container"
date: 2026-12-19
weight: 2
chapter: false
pre: "<b>5.5.2. </b>"
---

## Mục tiêu

Triển khai các container ứng dụng GamePulse trên Amazon EC2 và xác minh các service hoạt động chính xác trong môi trường production.

## Bước 1: Tìm hiểu kiến trúc container

GamePulse sử dụng nhiều container để phân tách chức năng của ứng dụng.

| Service | Chức năng | Cổng |
|---------|-----------|------|
| Gateway | Điểm truy cập công cộng, lưu trữ frontend và định tuyến API | 80/443 |
| Catalog | Thông tin trò chơi và Catalog API | 3001 |
| Analytics | Dữ liệu lịch sử và Analytics API | 3002 |
| Admin | API quản trị hệ thống | 3003 |
| Pipeline | Thu thập và xử lý dữ liệu | Workload nội bộ |

Gateway container sử dụng Caddy để phục vụ frontend và định tuyến các yêu cầu đến backend service tương ứng.

Chỉ gateway công bố các cổng ứng dụng ra máy chủ EC2. Các backend service giao tiếp thông qua mạng Docker nội bộ.

Pipeline là workload tùy chọn và không được khởi động trong quá trình triển khai production mặc định.

## Bước 2: Tải production container image

Workflow `deploy.yml` định nghĩa các bước build và push image lên GHCR. Môi trường trình diễn đã xác minh hoạt động của các image được chuẩn bị trên EC2 (gắn tag `ghcr.io/local/...`); quy trình push/pull và triển khai SSH hoàn chỉnh chưa được xác minh end-to-end trong đợt kiểm thử này.

Truy cập thư mục ứng dụng:

```bash
cd /home/ubuntu/Project-GamePulse
```

Đối với lần triển khai mới hoặc cập nhật ứng dụng được cấp quyền, tải các production image:

```bash
docker compose -f docker-compose.prod.yml \
  --env-file .env.prod pull
```

Chỉ chạy lệnh pull khi `GHCR_OWNER` trỏ đến image đã được xuất bản và có quyền truy cập; xác thực registry nếu image là private. Với image đã build cục bộ, không pull tag `local`. Sử dụng đúng cấu hình production và image đã chuẩn bị.

## Bước 3: Khởi động các container ứng dụng

Triển khai ứng dụng bằng Docker Compose:

```bash
docker compose -f docker-compose.prod.yml \
  --env-file .env.prod up -d --remove-orphans --wait
```

Lệnh trên thực hiện các thao tác sau:

- Tạo mới hoặc cập nhật các container ứng dụng cần thiết.
- Khởi động các service ở chế độ chạy nền.
- Loại bỏ các container thuộc những Compose service không còn được sử dụng.
- Chờ các service chuyển sang trạng thái running hoặc healthy.

Đối với hệ thống đang hoạt động, không cần thực hiện lại lệnh triển khai nếu chỉ muốn kiểm tra trạng thái.

## Bước 4: Kiểm tra trạng thái container

Kiểm tra trạng thái các production container:

```bash
docker compose -f docker-compose.prod.yml \
  --env-file .env.prod ps
```

![Các container GamePulse đang hoạt động](/images/18-running-containers.png)

Xác minh các service sau đang hoạt động:

- Gateway.
- Catalog.
- Analytics.
- Admin.

Các backend service cần có trạng thái healthy theo cấu hình health check tương ứng.

Pipeline không xuất hiện trong danh sách container đang chạy là điều bình thường khi collection profile tùy chọn chưa được kích hoạt.

## Bước 5: Tìm hiểu cơ chế định tuyến của gateway

Caddy Gateway định tuyến các yêu cầu đến service nội bộ tương ứng.

| Đường dẫn yêu cầu | Đích đến |
|-------------------|----------|
| / | Frontend công cộng |
| /api/catalog/* | Catalog service |
| /api/analytics/* | Analytics service |
| /api/admin/* | Admin service |
| /admin/ | Frontend quản trị |

Cấu hình này cung cấp một điểm truy cập tập trung cho ứng dụng, đồng thời giữ các cổng backend service bên trong mạng container.

### Bật HTTPS trên gateway

Sau khi cấu hình DNS, Security Group và `DOMAIN` (mục 5.5.1), chỉ khi cần cập nhật cấu hình gateway đang chạy, thực hiện:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d --no-deps --force-recreate gateway
docker compose -f docker-compose.prod.yml --env-file .env.prod logs --tail=100 gateway
```

Kiểm tra log có thông báo `certificate obtained successfully` khi cấp chứng chỉ lần đầu. Kiểm tra `curl -I https://your-gamepulse.duckdns.org` và chuyển hướng từ HTTP. Không xóa volume chứng chỉ.

## Bước 6: Tìm hiểu quy trình triển khai

Quy trình triển khai hiện tại của GamePulse sử dụng GitHub Actions để kiểm tra mã nguồn, xây dựng container image và phân phối chúng lên GitHub Container Registry.

Deployment job kết nối đến EC2 instance thông qua SSH và cập nhật các container ứng dụng bằng Docker Compose.

Một workflow riêng biệt đã kiểm thử thành công cơ chế xác thực AWS thông qua GitHub OpenID Connect và thực thi lệnh từ xa bằng AWS Systems Manager.

Cấu hình OIDC và Systems Manager sẽ được trình bày trong mục 5.6.

## Kết quả mong đợi

Các container ứng dụng GamePulse đang hoạt động trên Amazon EC2.

Gateway cung cấp điểm truy cập ứng dụng, trong khi các backend service giao tiếp với Amazon RDS thông qua cấu hình kết nối cơ sở dữ liệu tương ứng.

Khả năng truy cập ứng dụng và phản hồi API sẽ được xác minh trong mục 5.7.