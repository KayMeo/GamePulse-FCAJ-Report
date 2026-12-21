---
title: "Kết nối và chuẩn bị môi trường"
weight: 3
chapter: false
pre: "<b>5.3.3. </b>"
---

### Mục tiêu

Chuẩn bị môi trường EC2 với các phần mềm và tài nguyên hệ thống cần thiết để triển khai ứng dụng GamePulse bằng Docker Compose.

### 1. Kết nối đến EC2 Instance

Instance có thể được truy cập thông qua SSH bằng Key Pair đã cấu hình.

Ngoài ra, AWS Systems Manager Session Manager có thể được sử dụng sau khi thiết lập quyền IAM và kết nối SSM cần thiết. Nội dung cấu hình chi tiết được trình bày tại mục 5.6.

Để kết nối bằng Session Manager:

1. Truy cập **EC2 → Instances**.
2. Chọn Instance của GamePulse.
3. Chọn **Connect**.
4. Mở tab **Session Manager**.
5. Chọn **Connect**.

Kiểm tra hệ điều hành và trạng thái máy chủ:

```bash
whoami
cat /etc/os-release | grep PRETTY_NAME
uptime
```

![Kết nối terminal EC2](/images/09-ec2-connection.png)

### 2. Cập nhật các gói hệ thống

Cập nhật danh sách package và cài đặt các công cụ cần thiết.

```bash
sudo apt update
sudo apt install -y ca-certificates curl git
```

### 3. Cài đặt Docker Engine và Docker Compose

Cấu hình repository chính thức của Docker dành cho Ubuntu.

```bash
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL \
  https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Cài đặt Docker và các plugin cần thiết.

```bash
sudo apt update

sudo apt install -y docker-ce docker-ce-cli \
  containerd.io docker-buildx-plugin \
  docker-compose-plugin

sudo systemctl enable --now docker
```

Kiểm tra phiên bản các phần mềm đã cài đặt.

```bash
docker --version
docker compose version
git --version
```

![Kiểm tra môi trường triển khai](/images/10-ec2-environment.png)

Docker Compose được sử dụng để quản lý Gateway, các Backend API và Data Collection Pipeline tùy chọn của GamePulse.

Nếu truy cập bằng Session Manager, tài khoản shell ban đầu có thể là `ssm-user`. Thêm tài khoản triển khai `ubuntu` vào nhóm Docker nếu cần, sau đó bắt đầu phiên đăng nhập mới. Thành viên nhóm Docker có quyền tương đương root; chỉ cấp cho tài khoản quản trị được tin cậy.

```bash
sudo usermod -aG docker ubuntu
sudo -iu ubuntu
docker ps
```

### 4. Cấu hình bộ nhớ Swap

EC2 t3.small có dung lượng RAM 2 GiB. Để hạn chế nguy cơ thiếu bộ nhớ khi khối lượng xử lý tăng đột biến, hệ thống được bổ sung 2 GiB Swap.

Trên Instance mới chưa có Swap, thực hiện các lệnh sau:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Cấu hình Swap tự động được kích hoạt sau khi khởi động lại máy chủ.

```bash
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Không thực hiện lại bước tạo Swap nếu máy chủ đã được cấu hình trước đó.

### 5. Kiểm tra tài nguyên hệ thống

Kiểm tra dung lượng RAM, Swap và ổ đĩa.

```bash
free -h
swapon --show
df -h /
```

![Kiểm tra tài nguyên EC2](/images/11-ec2-resources.png)

Swap giúp hạn chế tình trạng thiếu bộ nhớ tạm thời nhưng không thay thế RAM vật lý hoặc đảm bảo hiệu năng của ứng dụng.

### Kết quả mong đợi

- Có thể kết nối đến EC2 Instance.
- Hệ điều hành Ubuntu Server 24.04 LTS hoạt động bình thường.
- Docker Engine, Docker Compose và Git đã được cài đặt.
- Bộ nhớ Swap 2 GiB đã được cấu hình.
- Máy chủ sẵn sàng cho quá trình triển khai ứng dụng.
