---
title: "Bảo mật CI/CD với GitHub OIDC"
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## Giới thiệu

Continuous Integration và Continuous Deployment (CI/CD) giúp tự động hóa quá trình kiểm thử, đóng gói và triển khai phần mềm. Tuy nhiên, khi hệ thống CI/CD cần truy cập hạ tầng cloud, việc quản lý thông tin xác thực trở thành một vấn đề bảo mật quan trọng.

Các phương pháp truyền thống thường sử dụng access key tồn tại lâu dài hoặc SSH private key được lưu trong repository secrets. Nếu bị lộ, những thông tin này có thể bị khai thác cho đến khi bị thu hồi hoặc hết hạn.

OpenID Connect (OIDC) cung cấp cơ chế xác thực thay thế. GitHub Actions có thể yêu cầu identity token, sau đó AWS Security Token Service (STS) trao đổi token này lấy AWS credentials tạm thời nếu danh tính thỏa mãn IAM role trust policy.

Trong GamePulse, GitHub Actions đảm nhiệm kiểm thử ứng dụng, xuất bản container image và triển khai. Một workflow riêng đã được sử dụng để kiểm tra xác thực GitHub OIDC và thực thi lệnh từ xa thông qua AWS Systems Manager.

Bài viết trình bày kiến trúc xác thực, quyền của workflow, IAM trust policy và kết quả kiểm tra.

## 1. Kiến trúc CI/CD của GamePulse

Repository GamePulse chứa các workflow GitHub Actions phục vụ kiểm tra ứng dụng và chuẩn bị các thành phần triển khai.

Các thành phần chính bao gồm:

- **GitHub Actions:** Chạy các quy trình CI/CD.
- **GitHub Container Registry (GHCR):** Lưu trữ container image.
- **AWS IAM:** Xác định danh tính GitHub nào được phép assume AWS role.
- **AWS STS:** Cấp thông tin xác thực tạm thời sau khi liên kết danh tính thành công.
- **AWS Systems Manager (SSM):** Hỗ trợ quản trị và thực thi lệnh từ xa trên EC2.
- **Amazon EC2:** Chạy các container đã triển khai.

Pipeline được chia thành giai đoạn kiểm tra ứng dụng và triển khai.

Workflow triển khai chính được kích hoạt thủ công bằng `workflow_dispatch`. Trước khi xuất bản container image lên GHCR, workflow chạy các quy trình kiểm tra frontend, backend services và data pipeline.

Hiện tại, workflow production sử dụng SSH để thực thi các lệnh Docker Compose trên EC2.

Một workflow kiểm thử riêng sử dụng OIDC để xác minh khả năng assume role trên AWS và chạy lệnh qua SSM.

Cần phân biệt rõ hai quy trình: OIDC kiểm thử thành công không đồng nghĩa với việc toàn bộ workflow triển khai chính đã chuyển từ SSH sang OIDC.

## 2. Rủi ro của thông tin xác thực dài hạn

Một pipeline truyền thống có thể kết nối AWS bằng access key ID và secret access key.

Cách triển khai này có những rủi ro:

1. Credentials có thể tiếp tục sử dụng cho đến khi bị thu hồi hoặc hết hạn.
2. Việc vô tình làm lộ credentials có thể dẫn đến truy cập AWS trái phép.
3. Quá trình xoay vòng access key làm tăng công việc vận hành.
4. Quyền IAM quá rộng làm tăng mức độ thiệt hại nếu thông tin bị đánh cắp.

Triển khai bằng SSH cũng đòi hỏi quản lý và bảo vệ private key.

Mặc dù GitHub Actions Secrets hỗ trợ lưu trữ thông tin nhạy cảm, việc giảm số lượng credentials tồn tại lâu dài vẫn là hướng tiếp cận phù hợp hơn khi có thể sử dụng cơ chế liên kết danh tính.

OIDC giải quyết vấn đề xác thực AWS mà không cần lưu AWS access key cố định trong repository.

Tuy nhiên, OIDC không tự động loại bỏ database password, container registry credentials hay SSH key được một workflow khác sử dụng.

## 3. Cơ chế hoạt động của GitHub OIDC

GitHub cung cấp OIDC identity provider cho các job GitHub Actions đáp ứng điều kiện.

Quá trình xác thực diễn ra như sau:

1. GitHub Actions job bắt đầu với quyền yêu cầu OIDC token.
2. GitHub phát hành token đã ký chứa thông tin danh tính workflow.
3. IAM role trust policy kiểm tra các thông tin trong token.
4. Nếu điều kiện hợp lệ, AWS STS cho phép assume role.
5. Workflow nhận AWS credentials tạm thời.
6. Các yêu cầu AWS API được kiểm tra theo permissions policy của role.

```text
GitHub Actions
      |
      | Yêu cầu OIDC token
      v
GitHub OIDC Provider
      |
      | Identity token
      v
AWS IAM + AWS STS
      |
      | Xác minh trust policy
      v
AWS Credentials tạm thời
      |
      v
AWS Systems Manager
      |
      | Run Command
      v
Amazon EC2
```

Cơ chế này giúp workflow xác thực với AWS mà không cần lưu AWS access key dài hạn trong GitHub Actions.

![AWS IAM Identity provider cấu hình GitHub OIDC](/images/22-github-oidc-provider.png)

## 4. Cấu hình IAM Trust Policy

Việc tạo IAM OIDC identity provider mới chỉ là bước đầu.

IAM role cần có trust policy quy định danh tính GitHub Actions nào được phép assume role.

Một trust policy có thể giới hạn repository, branch, token audience và identity provider.

Ví dụ sau giới hạn quyền cho branch `main` của repository GamePulse:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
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

`ACCOUNT_ID` là giá trị minh họa, cần được thay bằng AWS account ID tương ứng khi cấu hình thật.

Điều kiện `aud` xác nhận token được phát hành cho AWS STS.

Điều kiện `sub` giới hạn quyền assume role cho repository và branch được chỉ định.

Ngoài trust policy, IAM role cần permissions policy riêng để xác định các thao tác AWS mà workflow được phép thực hiện.

Trust policy không tự cấp quyền chạy SSM command hoặc truy cập các AWS API khác.

Đối với remote execution, quyền nên được giới hạn theo managed instance, SSM document và các thao tác cần thiết trong phạm vi IAM hỗ trợ.

![IAM role trust relationship, đã che thông tin định danh nhạy cảm](/images/24-github-oidc-trust-policy.png)

## 5. Cấu hình GitHub Actions sử dụng OIDC

Repository GamePulse có workflow riêng:

```text
.github/workflows/test-aws-oidc.yml
```

Workflow này dùng để kiểm tra AWS federation và thực thi lệnh từ xa thông qua Systems Manager.

Phần cấu hình xác thực chính:

```yaml
name: Test AWS OIDC

on:
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  test-oidc:
    runs-on: ubuntu-latest

    if: github.ref == 'refs/heads/main'

    steps:
      - name: Authenticate with AWS
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::ACCOUNT_ID:role/DEPLOY_ROLE
          aws-region: ap-southeast-2

      - name: Verify AWS identity
        run: aws sts get-caller-identity
```

Ví dụ đã thay ARN thật bằng giá trị minh họa.

Quyền:

```yaml
id-token: write
```

cho phép workflow yêu cầu OIDC token.

Quyền này không trực tiếp cấp quyền ghi lên AWS. Khả năng truy cập AWS vẫn phụ thuộc vào IAM role trust policy và permissions policy.

Action `aws-actions/configure-aws-credentials` trao đổi OIDC identity lấy AWS credentials tạm thời.

Lệnh `aws sts get-caller-identity` giúp xác minh danh tính AWS mà workflow đã assume thành công.

## 6. Thực thi lệnh từ xa bằng Systems Manager

Sau khi xác thực thành công, GamePulse kiểm tra khả năng thực thi lệnh từ xa bằng AWS Systems Manager Run Command.

Thay vì mở kết nối SSH từ GitHub runner, workflow gửi yêu cầu thực thi lệnh thông qua SSM.

Cấu trúc lệnh sử dụng:

```bash
COMMAND_ID=$(aws ssm send-command \
  --instance-ids INSTANCE_ID \
  --document-name AWS-RunShellScript \
  --parameters 'commands=["hostname","uptime","docker ps"]' \
  --query 'Command.CommandId' \
  --output text)

aws ssm wait command-executed \
  --command-id "$COMMAND_ID" \
  --instance-id INSTANCE_ID
```

`INSTANCE_ID` là giá trị minh họa thay cho định danh EC2 thật.

Các lệnh dùng để kiểm tra hostname, uptime và danh sách Docker container đang chạy.

Sau khi hoàn tất, workflow truy xuất kết quả:

```bash
aws ssm get-command-invocation \
  --command-id "$COMMAND_ID" \
  --instance-id INSTANCE_ID \
  --query StandardOutputContent \
  --output text
```

Để cơ chế này hoạt động, EC2 cần được nhận diện là SSM managed node, SSM Agent phải hoạt động, instance có quyền IAM phù hợp và có kết nối mạng đến các endpoint Systems Manager cần thiết.

Việc Run Command thành công cho thấy workflow có thể xác thực với AWS và yêu cầu thực thi lệnh từ xa mà không cần thiết lập SSH session.

Tuy nhiên, kết quả này chưa chứng minh toàn bộ quy trình production deployment đã chuyển sang SSM.

![GitHub Actions OIDC test workflow chạy thành công](/images/25-github-oidc-authentication.png)

![Kết quả thực thi lệnh trên AWS Systems Manager](/images/26-ssm-remote-execution.png)

## 7. Workflow triển khai hiện tại

Workflow production nằm tại:

```text
.github/workflows/deploy.yml
```

Quy trình gồm ba giai đoạn chính:

1. Chạy các workflow kiểm tra ứng dụng.
2. Build và push container image lên GHCR.
3. Kết nối EC2 bằng SSH và cập nhật các service Docker Compose.

Các thao tác triển khai tương đương:

```bash
git pull --ff-only origin main

docker compose \
  -f docker-compose.prod.yml \
  --env-file .env.prod \
  pull

docker compose \
  -f docker-compose.prod.yml \
  --env-file .env.prod \
  up -d --remove-orphans --wait
```

Đây là pipeline CI/CD triển khai đang được sử dụng.

Tuy nhiên, workflow vẫn phụ thuộc vào các GitHub secrets liên quan đến SSH.

Vì vậy, quá trình đánh giá bảo mật GamePulse phân biệt rõ:

- **Production deployment đã triển khai:** GitHub Actions, GHCR, SSH và Docker Compose.
- **AWS federation đã xác minh thành công:** GitHub OIDC, AWS STS và SSM Run Command.
- **Hướng cải tiến:** Chuyển toàn bộ workflow production sang OIDC và SSM với quyền IAM được giới hạn phù hợp.

## 8. Kết quả kiểm tra

OIDC smoke test đã hoàn thành thành công.

Các khả năng được xác minh gồm:

- GitHub Actions yêu cầu được OIDC identity token.
- AWS STS chấp nhận assume role.
- Workflow nhận AWS credentials tạm thời.
- Systems Manager nhận được yêu cầu thực thi lệnh.
- EC2 thực hiện các lệnh kiểm tra.
- GitHub Actions truy xuất được kết quả thực thi.

Kết quả chứng minh cơ chế AWS federation và SSM remote execution có thể hoạt động trên hạ tầng GamePulse.

Tuy nhiên, bài kiểm tra không đồng nghĩa với việc tất cả workflow, credentials hoặc thao tác triển khai production đã được chuyển đổi.

## 9. Bài học rút ra

OIDC cải thiện bảo mật CI/CD nhờ giảm sự phụ thuộc vào AWS access key cố định.

Tuy nhiên, triển khai federation an toàn không chỉ là kích hoạt identity provider.

IAM trust policy cần giới hạn phù hợp, permissions policy phải tuân thủ nguyên tắc đặc quyền tối thiểu, danh tính workflow cần được kiểm soát và cơ chế remote execution phải được kiểm tra thực tế.

GamePulse đã xây dựng được pipeline triển khai bằng SSH hoạt động và xác minh thành công nền tảng kỹ thuật cho phương pháp triển khai AWS-native an toàn hơn.

Hướng cải tiến tiếp theo là tích hợp OIDC và SSM vào workflow chính, loại bỏ những SSH credentials không còn cần thiết và bổ sung cơ chế audit cũng như rollback đáng tin cậy.

## Tài liệu tham khảo

1. [GitHub Docs – Configuring OpenID Connect in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
2. [AWS – Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
3. [AWS – Running commands using Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/running-commands-console.html)
4. [GamePulse – OIDC Test Workflow](https://github.com/KayMeo/Project-GamePulse/blob/main/.github/workflows/test-aws-oidc.yml)
5. [GamePulse – Deployment Workflow](https://github.com/KayMeo/Project-GamePulse/blob/main/.github/workflows/deploy.yml)
