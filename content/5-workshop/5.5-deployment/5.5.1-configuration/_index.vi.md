---
title: "Chuẩn bị cấu hình production"
date: 2026-12-19
weight: 1
chapter: false
pre: "<b>5.5.1. </b>"
---

## Mục tiêu

Chuẩn bị môi trường production của GamePulse trên Amazon EC2, bao gồm cấu hình container, kết nối cơ sở dữ liệu và bảo vệ các biến môi trường chứa thông tin nhạy cảm.

## Bước 1: Truy cập thư mục ứng dụng

Kết nối đến EC2 instance thông qua AWS Systems Manager Session Manager.

Chuyển sang tài khoản triển khai ứng dụng:

```bash
sudo -iu ubuntu
```

Truy cập thư mục ứng dụng GamePulse:

```bash
cd /home/ubuntu/Project-GamePulse
```

Kiểm tra thư mục hiện tại:

```bash
pwd
```

Thư mục ứng dụng chứa mã nguồn, cấu hình Docker Compose, cấu hình gateway và các file mẫu cấu hình môi trường.

Với một máy chủ mới chưa có mã nguồn, sau khi chuyển sang tài khoản `ubuntu`, clone repository vào thư mục riêng rồi chuyển vào thư mục ứng dụng lồng bên trong:

```bash
git clone https://github.com/KayMeo/Project-GamePulse.git ~/gamepulse-source
cd ~/gamepulse-source/Project-GamePulse
```

Đường dẫn `/home/ubuntu/Project-GamePulse` là thư mục ứng dụng đã được chuẩn bị trong môi trường trình diễn. Nếu dùng đường dẫn clone mới, thực hiện các lệnh tiếp theo tại thư mục thực tế chứa `docker-compose.prod.yml`. Không sao chép đè lên môi trường đang chạy.

## Bước 2: Chuẩn bị file cấu hình production

GamePulse sử dụng các file cấu hình sau:

| File | Mục đích |
|------|----------|
| docker-compose.prod.yml | Định nghĩa các container production và quan hệ phụ thuộc giữa các service |
| .env.prod.example | Cung cấp mẫu cấu hình môi trường |
| .env.prod | Lưu trữ các biến môi trường production thực tế |

Đối với lần triển khai mới, tạo file cấu hình production từ file mẫu:

```bash
test -e .env.prod || (umask 077; cp .env.prod.example .env.prod)
```

Không ghi đè file cấu hình production đã tồn tại.

Chỉnh sửa cấu hình:

```bash
nano .env.prod
```

Thiết lập các biến môi trường cần thiết tương ứng với tài nguyên AWS đã triển khai.

| Biến môi trường | Mục đích |
|-----------------|----------|
| GHCR_OWNER | Chủ sở hữu GitHub Container Registry |
| DOMAIN | Hostname hoặc tên miền ứng dụng |
| DATABASE_URL_CATALOG | Kết nối cơ sở dữ liệu của Catalog |
| DATABASE_URL_ANALYTICS | Kết nối cơ sở dữ liệu của Analytics |
| DATABASE_URL_ADMIN | Kết nối cơ sở dữ liệu của Admin |
| DATABASE_URL_PIPELINE | Kết nối cơ sở dữ liệu của data pipeline |
| RAW_STORAGE | Chế độ lưu trữ dữ liệu thô |
| S3_BUCKET | Tên Amazon S3 bucket |
| AWS_REGION | Khu vực triển khai AWS |

Đối với môi trường GamePulse, khu vực AWS được cấu hình như sau:

```env
AWS_REGION=ap-southeast-2
```

Khi sử dụng Amazon S3 để lưu trữ dữ liệu của data pipeline, cấu hình chế độ lưu trữ và tên bucket tương ứng.

### Cấu hình HTTPS

Tạo tên miền DuckDNS của riêng bạn, trỏ bản ghi DNS về địa chỉ IPv4 công khai của EC2 (ưu tiên Elastic IP nếu đã cấp phát), sau đó thiết lập `DOMAIN` bằng hostname, không thêm `https://` hoặc `:80`.

```env
DOMAIN=your-gamepulse.duckdns.org
```

Tên miền trình diễn là `pjgamepulse.duckdns.org`. Cần mở TCP 80 và 443 theo mục 5.3.1. Caddy sử dụng biến DOMAIN để tự động cấu hình TLS; giữ các volume `caddy_data` và `caddy_config` để lưu trạng thái chứng chỉ.

## Bước 3: Cấu hình kết nối Amazon RDS

Mỗi backend service sử dụng cấu hình kết nối cơ sở dữ liệu riêng biệt.

Ví dụ sau minh họa định dạng kết nối của Catalog service:

```env
DATABASE_URL_CATALOG=postgres://catalog_ro:PASSWORD@RDS-ENDPOINT:5432/gamepulse?sslmode=require
```

Thay thế các giá trị mẫu bằng thông tin xác thực cơ sở dữ liệu và RDS endpoint tương ứng.

Việc sử dụng các tài khoản cơ sở dữ liệu riêng biệt cho phép phân quyền truy cập dựa trên chức năng của từng service.

Cấu hình triển khai hiện tại yêu cầu kết nối cơ sở dữ liệu được mã hóa thông qua `sslmode=require`.

## Bước 4: Bảo vệ cấu hình production

File cấu hình production chứa thông tin nhạy cảm và không được commit lên source code repository.

Giới hạn quyền truy cập file:

```bash
chmod 600 .env.prod
```

Kiểm tra các file cấu hình:

```bash
ls -l docker-compose.prod.yml .env.prod .env.prod.example
```

File `.env.prod` cần có định dạng quyền truy cập như sau:

```text
-rw-------
```

Cấu hình này giới hạn quyền truy cập file thông thường cho chủ sở hữu.

## Bước 5: Kiểm tra cấu hình Docker Compose

Liệt kê các service được định nghĩa trong cấu hình production:

```bash
docker compose -f docker-compose.prod.yml \
  --env-file .env.prod config --services
```

![Cấu hình production của GamePulse](/images/17-production-config.png)

Lệnh này kiểm tra khả năng xử lý cấu hình của Docker Compose và liệt kê các service mà không hiển thị giá trị của các biến môi trường.

## Lưu ý bảo mật

- Lưu trữ thông tin xác thực production bên ngoài mã nguồn.
- Giới hạn quyền truy cập file cấu hình production.
- Sử dụng thông tin xác thực cơ sở dữ liệu riêng cho từng service.
- Sử dụng EC2 IAM Role để truy cập Amazon S3 thay vì lưu AWS Access Key dài hạn trên máy chủ.
- Không công khai trực tiếp các cổng backend service nội bộ ra Internet.

## Kết quả mong đợi

Cấu hình môi trường production đã được chuẩn bị, bảo vệ và sẵn sàng cho quá trình triển khai container.

Docker Compose có thể xử lý cấu hình và các service đã có thông tin kết nối cần thiết đến hạ tầng AWS.