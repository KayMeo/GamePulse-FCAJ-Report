---
title: "Cấu hình GitHub OIDC Federation"
date: 2026-12-19
weight: 3
chapter: false
pre: "<b>5.6.3. </b>"
---

## Mục tiêu

Thiết lập cơ chế liên kết danh tính giữa GitHub Actions và AWS thông qua OpenID Connect (OIDC).

Cấu hình này cho phép các GitHub Actions workflow được cấp quyền nhận thông tin xác thực AWS tạm thời mà không cần lưu AWS Access Key dài hạn trong GitHub repository secrets.

## Bước 1: Tạo OIDC Identity Provider

1. Truy cập AWS Management Console.
2. Chọn **IAM > Identity providers**.
3. Chọn **Add provider**.
4. Chọn **OpenID Connect** tại phần provider type.
5. Cấu hình các giá trị sau:

| Thông số | Giá trị |
|----------|---------|
| Provider URL | https://token.actions.githubusercontent.com |
| Audience | sts.amazonaws.com |

6. Chọn **Add provider**.

Nếu GitHub OIDC Provider đã tồn tại trong AWS Account, sử dụng lại provider hiện có.

![GitHub OIDC Identity Provider](/images/22-github-oidc-provider.png)

## Bước 2: Tạo IAM Role cho GitHub Actions

Truy cập **IAM > Roles > Create role**.

Cấu hình trusted entity:

- Trusted entity type: **Web identity**.
- Identity provider: `token.actions.githubusercontent.com`.
- Audience: `sts.amazonaws.com`.

Thiết lập tên role:

```text
gamepulse-github-deploy-role
```

Role này được sử dụng bởi các GitHub Actions workflow được cấp quyền để nhận thông tin xác thực AWS tạm thời.

## Bước 3: Cấu hình quyền IAM Role

IAM Role của GitHub Actions cần có quyền thực hiện các thao tác AWS được cấp phép.

Đối với quá trình kiểm thử thực thi lệnh từ xa của GamePulse, các Systems Manager action liên quan bao gồm:

| Action | Mục đích |
|--------|----------|
| ssm:SendCommand | Gửi lệnh thực thi từ xa |
| ssm:GetCommandInvocation | Truy xuất trạng thái và kết quả thực thi lệnh |

Quyền gửi lệnh nên được giới hạn đến EC2 instance và SSM document được cấp phép tại những vị trí hỗ trợ phân quyền theo tài nguyên.

Một số thao tác truy xuất trạng thái yêu cầu sử dụng wildcard resource do không hỗ trợ phân quyền ở cấp tài nguyên.

Role không cần được cấp toàn quyền quản trị AWS.

Kiểm tra các permissions policy được liên kết với IAM Role của GamePulse.

![Quyền IAM Role của GitHub Actions](/images/23-github-oidc-role.png)

## Bước 4: Cấu hình Trust Relationship

IAM Role Trust Policy xác định những danh tính bên ngoài được phép assume role.

Ví dụ sau giới hạn quyền truy cập đến GamePulse repository và branch main:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<AWS-ACCOUNT-ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:KayMeo/Project-GamePulse:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

Thay thế `<AWS-ACCOUNT-ID>` bằng AWS Account ID tương ứng.

Trust Policy chứa hai điều kiện quan trọng:

- `aud` xác minh đối tượng nhận token.
- `sub` giới hạn danh tính GitHub được tin cậy theo repository và branch đã chỉ định.

Mở tab **Trust relationships** của IAM Role để kiểm tra policy đã triển khai.

![GitHub OIDC Trust Relationship](/images/24-github-oidc-trust-policy.png)

## Bước 5: Tìm hiểu quy trình xác thực

Quy trình xác thực hoạt động như sau:

1. GitHub Actions workflow được cấp quyền yêu cầu OIDC token.
2. GitHub phát hành identity token đã được ký.
3. AWS Security Token Service xác minh token dựa trên Identity Provider và Trust Policy đã cấu hình.
4. AWS STS cấp thông tin xác thực tạm thời cho IAM Role.
5. Workflow sử dụng thông tin xác thực để thực hiện các thao tác AWS được cấp quyền.
6. Thông tin xác thực hết hạn sau khoảng thời gian được cấu hình.

Cơ chế này loại bỏ nhu cầu duy trì AWS Access Key dài hạn cho workflow sử dụng OIDC.

## Lưu ý bảo mật

IAM Trust Policy và Permissions Policy có chức năng khác nhau.

Trust Policy kiểm soát danh tính nào được phép assume role, trong khi Permissions Policy kiểm soát những thao tác AWS có thể được thực hiện sau khi assume role thành công.

Cả hai loại policy đều cần được giới hạn theo nguyên tắc đặc quyền tối thiểu.

Cấu hình OIDC cũng nên được kết hợp với cơ chế kiểm soát quyền truy cập repository và bảo vệ branch phù hợp.

## Kết quả mong đợi

GitHub Actions có thể thiết lập mối quan hệ tin cậy với AWS và nhận thông tin xác thực tạm thời cho IAM Role đã cấu hình.

Cơ chế xác thực đã sẵn sàng để được kiểm tra thông qua một GitHub Actions workflow riêng biệt.