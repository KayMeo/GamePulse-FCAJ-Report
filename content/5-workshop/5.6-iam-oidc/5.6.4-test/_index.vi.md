---
title: "Kiểm tra thực thi lệnh từ xa an toàn"
date: 2026-12-19
weight: 4
chapter: false
pre: "<b>5.6.4. </b>"
---

## Mục tiêu

Xác minh GitHub Actions có thể xác thực với AWS thông qua OpenID Connect và thực thi lệnh từ xa trên EC2 instance của GamePulse bằng AWS Systems Manager Run Command.

Quá trình kiểm thử minh họa cơ chế thực thi lệnh từ xa không yêu cầu SSH Key hoặc AWS Access Key dài hạn.

## Bước 1: Chuẩn bị GitHub Actions Workflow

GamePulse repository chứa một workflow riêng biệt để kiểm tra OIDC:

```text
.github/workflows/test-aws-oidc.yml
```

Workflow được kích hoạt thủ công thông qua GitHub Actions và giới hạn thực thi trên branch main.

Workflow thực hiện các thao tác sau:

- Yêu cầu GitHub OIDC token.
- Assume AWS IAM Role đã cấu hình.
- Xác minh danh tính AWS.
- Gửi lệnh thực thi từ xa thông qua AWS Systems Manager.
- Chờ quá trình thực thi hoàn thành.
- Truy xuất kết quả thực thi.

## Bước 2: Cấu hình quyền Workflow

Workflow yêu cầu các quyền GitHub Actions sau:

```yaml
permissions:
  id-token: write
  contents: read
```

Quyền `id-token: write` cho phép workflow yêu cầu OIDC token.

Quyền `contents: read` cung cấp quyền đọc nội dung repository.

## Bước 3: Cấu hình thông tin xác thực AWS tạm thời

Workflow sử dụng AWS credentials configuration action.

Ví dụ sau minh họa cấu hình xác thực:

```yaml
- name: Configure AWS credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::<AWS-ACCOUNT-ID>:role/gamepulse-github-deploy-role
    aws-region: ap-southeast-2
```

Thay thế AWS Account ID mẫu bằng Account ID tương ứng.

Action thực hiện trao đổi GitHub OIDC token để nhận thông tin xác thực AWS tạm thời thông qua AWS STS.

## Bước 4: Xác minh danh tính AWS

Sau khi xác thực, thực hiện lệnh:

```bash
aws sts get-caller-identity
```

Lệnh này trả về thông tin về danh tính AWS đã được xác thực, bao gồm ARN của assumed role.

Mở GitHub Actions workflow đã hoàn thành và kiểm tra bước **Verify AWS identity**.

![Xác thực GitHub OIDC thành công](/images/25-github-oidc-authentication.png)

Kết quả thành công xác nhận GitHub Actions có thể assume IAM Role đã cấu hình.

## Bước 5: Thực thi lệnh từ xa bằng Systems Manager

Workflow sử dụng AWS-managed document `AWS-RunShellScript` để thực thi các lệnh kiểm tra trên EC2 instance của GamePulse.

Ví dụ sau minh họa quá trình gửi lệnh thực thi:

```bash
COMMAND_ID=$(aws ssm send-command \
  --instance-ids "<EC2-INSTANCE-ID>" \
  --document-name "AWS-RunShellScript" \
  --parameters 'commands=["hostname","uptime","docker ps"]' \
  --query "Command.CommandId" \
  --output text)
```

Thay thế `<EC2-INSTANCE-ID>` bằng Instance ID của managed EC2 cần kiểm tra.

Các lệnh từ xa thực hiện kiểm tra hạ tầng cơ bản:

| Lệnh | Mục đích |
|------|----------|
| hostname | Xác định máy chủ đích |
| uptime | Kiểm tra trạng thái hoạt động của hệ điều hành |
| docker ps | Kiểm tra các container ứng dụng đang chạy |

Các lệnh này không thay đổi ứng dụng hoặc cơ sở dữ liệu.

## Bước 6: Chờ quá trình thực thi hoàn thành

Chờ đến khi lệnh từ xa được thực thi thành công:

```bash
aws ssm wait command-executed \
  --command-id "$COMMAND_ID" \
  --instance-id "<EC2-INSTANCE-ID>"
```

Truy xuất kết quả thực thi:

```bash
aws ssm get-command-invocation \
  --command-id "$COMMAND_ID" \
  --instance-id "<EC2-INSTANCE-ID>" \
  --query "StandardOutputContent" \
  --output text
```

Kiểm tra bước **Test SSM Run Command** trong GitHub Actions workflow đã hoàn thành.

![Thực thi lệnh từ xa bằng Systems Manager thành công](/images/26-ssm-remote-execution.png)

Kết quả xác nhận workflow có thể kiểm tra EC2 instance và các Docker container đang hoạt động từ xa.

## Bước 7: Đánh giá cải tiến bảo mật

Việc kết hợp OIDC và Systems Manager cung cấp một số lợi ích so với phương thức thực thi lệnh từ xa thông qua SSH truyền thống.

| Tiêu chí | Thực thi qua SSH | OIDC và Systems Manager |
|----------|------------------|-------------------------|
| Xác thực | SSH Key | Thông tin xác thực AWS tạm thời |
| Kết nối SSH trực tiếp chiều vào | Cần thiết | Không cần thiết |
| Kiểm soát truy cập | Quyền SSH và hệ điều hành | IAM Policy và Trust Relationship |
| Thực thi từ xa | SSH Session | Systems Manager Run Command |
| Thời hạn thông tin xác thực | Phụ thuộc quản lý SSH Key | Phiên AWS tạm thời |

Systems Manager Run Command là chức năng quản trị có quyền hạn cao và cần được giới hạn đến các workflow và instance được cấp phép.

## Phạm vi triển khai

Quy trình triển khai ứng dụng GamePulse hiện tại vẫn sử dụng SSH để cập nhật container.

Workflow OIDC và Systems Manager được triển khai và kiểm thử riêng biệt nhằm xác minh cơ chế thực thi lệnh từ xa an toàn.

Việc chuyển đổi toàn bộ quy trình triển khai sang OIDC và Systems Manager là một hướng cải tiến trong tương lai, chưa phải chức năng đã hoàn thành trong cấu hình triển khai hiện tại.

## Kết quả mong đợi

GitHub Actions verification workflow hoàn thành thành công.

GitHub Actions có thể xác thực với AWS bằng thông tin xác thực tạm thời và thực thi các lệnh được cấp quyền trên EC2 instance của GamePulse thông qua AWS Systems Manager.

Kết quả này xác nhận tính khả thi của cơ chế thực thi lệnh từ xa được kiểm soát bằng IAM mà không yêu cầu thông tin xác thực SSH cho workflow đã kiểm thử.