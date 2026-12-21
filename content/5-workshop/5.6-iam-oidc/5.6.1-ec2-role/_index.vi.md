---
title: "Cấu hình EC2 IAM Role"
date: 2026-12-19
weight: 1
chapter: false
pre: "<b>5.6.1. </b>"
---

## Mục tiêu

Cấu hình IAM Role cho phép EC2 instance của GamePulse tương tác với các dịch vụ AWS được cấp quyền mà không cần lưu trữ AWS Access Key dài hạn trên máy chủ ứng dụng.

## Bước 1: Tạo IAM Role

1. Truy cập AWS Management Console.
2. Chọn **IAM > Roles**.
3. Chọn **Create role**.
4. Chọn **AWS service** tại phần trusted entity type.
5. Chọn **EC2** tại phần use case.
6. Tiếp tục đến phần cấu hình quyền.

Dịch vụ EC2 được phép assume role và nhận thông tin xác thực AWS tạm thời.

## Bước 2: Cấu hình quyền AWS Systems Manager

Gắn AWS managed policy sau:

```text
AmazonSSMManagedInstanceCore
```

Policy này cung cấp các quyền cần thiết để SSM Agent giao tiếp với AWS Systems Manager.

Qua đó, EC2 có thể sử dụng các chức năng quản lý được hỗ trợ như Session Manager và Run Command.

## Bước 3: Tạo Amazon S3 Policy tùy chỉnh

GamePulse sử dụng Amazon S3 để lưu trữ dữ liệu thô được thu thập và các file lưu trữ cơ sở dữ liệu.

Thay vì cấp toàn quyền truy cập Amazon S3, tạo IAM Policy tùy chỉnh nhằm giới hạn quyền truy cập đến bucket và các object prefix cần thiết.

Truy cập **IAM > Policies > Create policy** và chọn trình chỉnh sửa JSON.

Policy sau thể hiện cấu hình quyền truy cập S3 được sử dụng trong GamePulse:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::gamepulse-data-prod",
      "Condition": {
        "StringLike": {
          "s3:prefix": [
            "raw/*",
            "dumps/*"
          ]
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": [
        "arn:aws:s3:::gamepulse-data-prod/raw/*",
        "arn:aws:s3:::gamepulse-data-prod/dumps/*"
      ]
    }
  ]
}
```

Đối với môi trường triển khai khác, thay thế tên bucket bằng Amazon S3 bucket tương ứng.

Policy cấp các quyền sau:

| Quyền | Mục đích |
|-------|----------|
| s3:ListBucket | Liệt kê object thuộc các prefix được cấp quyền |
| s3:GetObject | Đọc các object được cấp quyền |
| s3:PutObject | Tải object lên các vị trí được cấp quyền |

Policy không cấp toàn quyền truy cập S3 hoặc quyền xóa object.

## Bước 4: Gắn IAM Role vào EC2

Sau khi tạo IAM Role và gắn các policy cần thiết:

1. Truy cập **EC2 > Instances**.
2. Chọn EC2 instance của GamePulse.
3. Chọn **Actions > Security > Modify IAM role**.
4. Chọn IAM Role đã cấu hình.
5. Lưu thay đổi.

Đối với hệ thống đang hoạt động, chỉ cần kiểm tra role đã được gắn thay vì thay thế role hiện tại.

## Bước 5: Kiểm tra quyền IAM

Truy cập IAM Role được liên kết với EC2 instance của GamePulse.

Kiểm tra danh sách permissions policies đã được gắn.

![IAM Role của GamePulse EC2](/images/19-ec2-iam-role.png)

Mở Amazon S3 Policy tùy chỉnh và kiểm tra cấu hình JSON.

![S3 Policy giới hạn quyền truy cập của GamePulse](/images/20-ec2-s3-policy.png)

Kiểm tra từ EC2 bằng AWS CLI v2 (không nhập access key dài hạn). Dùng bucket và prefix đã được cấp quyền:

```bash
aws sts get-caller-identity --region ap-southeast-2
aws s3 ls "s3://<BUCKET-NAME>/raw/" --region ap-southeast-2
```

Thay `<BUCKET-NAME>` bằng tên bucket của bạn. Kết quả kỳ vọng là danh tính assumed role và danh sách object trong prefix được cấp quyền; không chụp lại ARN hoặc mã tài khoản thật trong báo cáo công khai.

## Lưu ý bảo mật

Việc sử dụng EC2 IAM Role cho phép ứng dụng và các AWS SDK được hỗ trợ nhận thông tin xác thực tạm thời thông qua EC2 instance profile.

Cách tiếp cận này loại bỏ nhu cầu phân phối AWS Access Key dài hạn theo phương thức thủ công trên máy chủ ứng dụng.

Giới hạn S3 Policy theo action, resource và object prefix cũng giúp giảm phạm vi ảnh hưởng khi xảy ra truy cập trái phép.

## Kết quả mong đợi

EC2 instance của GamePulse được liên kết với IAM Role có quyền sử dụng AWS Systems Manager và thực hiện các thao tác Amazon S3 trong phạm vi được cấp phép.

IAM Role hỗ trợ hoạt động của ứng dụng và quản lý hạ tầng theo nguyên tắc đặc quyền tối thiểu.