---
title: "Kiểm tra truy cập cơ sở dữ liệu"
date: 2026-12-19
weight: 3
chapter: false
pre: "<b>5.4.3. </b>"
---

## Mục tiêu

Xác minh EC2 instance của GamePulse có thể thiết lập kết nối được xác thực và mã hóa đến Amazon RDS, đồng thời truy cập dữ liệu ứng dụng đã được khôi phục.

## Bước 1: Kết nối đến EC2 instance

1. Truy cập Amazon EC2 Console.
2. Chọn EC2 instance của GamePulse.
3. Chọn **Connect**.
4. Mở tab **Session Manager**.
5. Chọn **Connect**.

## Bước 2: Chuẩn bị PostgreSQL client

Kiểm tra PostgreSQL client đã được cài đặt hay chưa:

```bash
psql --version
```

Nếu chưa có PostgreSQL client, thực hiện các lệnh sau:

```bash
sudo apt update
sudo apt install -y postgresql-client
```

## Bước 3: Kết nối đến Amazon RDS

Sử dụng PostgreSQL client để kết nối đến cơ sở dữ liệu RDS:

```bash
psql "host=<RDS-ENDPOINT> port=5432 dbname=gamepulse user=postgres sslmode=require"
```

Thay thế `<RDS-ENDPOINT>` bằng endpoint thực tế của cơ sở dữ liệu và nhập mật khẩu khi được yêu cầu.

Tham số `sslmode=require` yêu cầu sử dụng kết nối mã hóa giữa PostgreSQL client và máy chủ cơ sở dữ liệu.

Sau khi kết nối thành công, thực hiện các lệnh sau:

```sql
\conninfo

SELECT current_database(), current_user;

SELECT version();
```

![Kết nối PostgreSQL thành công](/images/15-rds-connection-test.png)

Kết quả xác nhận EC2 instance có thể thiết lập kết nối PostgreSQL được xác thực đến Amazon RDS.

### Chuẩn bị dữ liệu tại môi trường mới

RDS mới không tự có schema và dữ liệu GamePulse. Trong dự án, bộ dữ liệu đã được khôi phục từ bản sao lưu chuẩn bị trước. Khi tái thực hiện, dùng bản sao lưu đã kiểm tra, có schema, quyền và dữ liệu phù hợp với phiên bản ứng dụng. Tài liệu `infra/db` trong repository chỉ mô tả schema dev; không dùng mật khẩu local cho production. Nếu có bản sao lưu định dạng custom của PostgreSQL, ví dụ lệnh khôi phục vào database mới trống:

```bash
PGSSLMODE=verify-full PGSSLROOTCERT=/path/to/rds-ca-bundle.pem \
  pg_restore -h "<RDS-ENDPOINT>" -p 5432 -U "<DB-ADMIN>" \
  -d gamepulse --exit-on-error /path/to/gamepulse.dump
```

Thay các placeholder, chuẩn bị CA bundle và role/grant production tương thích trước khi chạy. Không khôi phục đè database đang phục vụ demo. File dump dữ liệu production không được đính kèm công khai; cần bản sao lưu được phép truy cập hoặc bộ dữ liệu tự chuẩn bị. Xem [tài liệu schema](https://github.com/KayMeo/Project-GamePulse/tree/main/Project-GamePulse/infra/db).

## Bước 4: Kiểm tra các database schema

Thực hiện truy vấn sau để kiểm tra các schema của ứng dụng:

```sql
SELECT schema_name
FROM information_schema.schemata
WHERE schema_name IN ('core', 'marts', 'ops', 'raw');
```

Cơ sở dữ liệu GamePulse được tổ chức thành các schema riêng biệt:

| Schema | Mục đích |
|--------|----------|
| core | Dữ liệu chính của ứng dụng |
| marts | Dữ liệu phục vụ phân tích |
| ops | Dữ liệu vận hành |
| raw | Dữ liệu thô được thu thập |

## Bước 5: Kiểm tra dữ liệu đã được khôi phục

Thực hiện truy vấn sau để xác minh dữ liệu trò chơi:

```sql
SELECT COUNT(*) FROM core.dim_game;
```

![Kiểm tra dữ liệu GamePulse](/images/16-rds-data-verification.png)

Bộ dữ liệu trình diễn đã được khôi phục chứa khoảng 1.000 bản ghi trò chơi.

Các truy vấn kiểm tra chỉ thực hiện thao tác đọc và không thay đổi dữ liệu của ứng dụng.

Thoát khỏi PostgreSQL client:

```sql
\q
```

## Lưu ý bảo mật

Cấu hình triển khai hiện tại yêu cầu kết nối PostgreSQL được mã hóa thông qua `sslmode=require`.

Tuy nhiên, cấu hình này chưa bắt buộc xác minh đầy đủ chứng chỉ và tên máy chủ cơ sở dữ liệu.

Đối với môi trường production có yêu cầu bảo mật cao hơn, nên cấu hình Amazon RDS CA certificate bundle kết hợp với `sslmode=verify-full`.

## Kết quả mong đợi

Quá trình kiểm tra xác nhận rằng:

- EC2 có thể kết nối đến Amazon RDS thông qua mạng VPC đã cấu hình.
- Cơ chế xác thực PostgreSQL hoạt động chính xác.
- Kết nối cơ sở dữ liệu sử dụng đường truyền mã hóa.
- Các schema và dữ liệu trò chơi đã được khôi phục có thể truy cập thành công.

Cơ sở dữ liệu đã sẵn sàng phục vụ các service của GamePulse.