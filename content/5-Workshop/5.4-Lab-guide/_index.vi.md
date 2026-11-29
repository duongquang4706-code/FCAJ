---
title: "Hướng dẫn triển khai từng bước"
date: 2026-11-11
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

# Hướng dẫn triển khai từng bước

Thứ tự dưới đây có một điểm vòng: backend cần domain CloudFront để cấu hình
Cognito callback, còn lớp edge cần domain API. Vì vậy ta deploy backend trước với
domain tạm, tạo edge, rồi cập nhật backend lần hai.

> **Trước khi bắt đầu:** dùng account AWS riêng hoặc stack name mới. Không chạy
> các lệnh này lên deployment đang chạy mà bạn muốn giữ.

### Bước 1 — Lấy mã nguồn và cấu hình

```bash
git clone <repo-url> notecollab
cd notecollab
aws configure set region ap-southeast-1
aws sts get-caller-identity
```

### Bước 2 — Deploy backend lần đầu

```bash
cd backend
sam build
sam deploy --guided
```

Tham số cần nhập:

| Tham số | Giá trị |
|---|---|
| Stack Name | `notecollab` |
| AWS Region | `ap-southeast-1` |
| Stage | `dev` |
| FrontendUrl | `https://example.com` (tạm, thay ở bước 6) |
| AlertEmail | email nhận cảnh báo |
| OriginVerify | chuỗi bí mật tự chọn — nhớ lại để dùng ở bước 4 |
| ImageCookieKeyPairId | `temporary-key-id` (thay ở bước 6) |

> `ImageCookieKeyPairId` chỉ cần đúng định dạng cho lần deploy đầu. Giá trị thật
> là `PublicKeyId` do edge stack tạo ở bước 4.

Ghi lại các output: `ApiUrl`, `TableName`, `UserPoolId`, `UserPoolClientId`,
`ImagesBucket`, `CognitoHostedUiDomain`.

Kiểm tra:

```bash
curl -s -o /dev/null -w "%{http_code}\n" <ApiUrl>/hello
```

### Bước 3 — Tạo khoá ký cookie ảnh

```bash
openssl genrsa -out private.pem 2048
openssl rsa -in private.pem -pubout -out public.pem

# public key (String) — phải có ở cả 2 region
aws ssm put-parameter --region ap-southeast-1 --name /notecollab/edge-public-key \
  --type String --value "$(cat public.pem)"
aws ssm put-parameter --region us-east-1 --name /notecollab/edge-public-key \
  --type String --value "$(cat public.pem)"

# private key (SecureString, base64 của PEM)
# Linux / Git Bash:
base64 -w0 private.pem > private.b64
# macOS: base64 -i private.pem -o private.b64
aws ssm put-parameter --region ap-southeast-1 --name /notecollab/cloudfront-image-signer \
  --type SecureString --value "$(cat private.b64)"
```

Sau khi xong, xoá `private.pem` và `private.b64` khỏi máy.

### Bước 4 — Deploy lớp edge (CloudFront + WAF)

```bash
aws cloudformation deploy \
  --template-file infra/edge.template.yaml \
  --stack-name notecollab-edge \
  --region us-east-1 \
  --parameter-overrides \
    ApiDomain=<domain cua ApiUrl khong co https://> \
    OriginVerify=<dung secret o buoc 2>
```

Nếu bucket S3 khác mặc định, thêm:

```bash
    FrontendBucket=<frontend-bucket> \
    ImagesBucket=<images-bucket>
```

Lấy output:

```bash
aws cloudformation describe-stacks --stack-name notecollab-edge --region us-east-1 \
  --query "Stacks[0].Outputs" --output table
```

Cần: `DistributionId`, `DistributionDomainName`, `PublicKeyId`.

### Bước 5 — Cấp bucket policy cho distribution mới

```bash
python infra/update_bucket_policies.py <DistributionId>
```

Nếu chuyển từ distribution cũ, truyền thêm id cũ để không đứt site:

```bash
python infra/update_bucket_policies.py <new-id> <old-id>
```

### Bước 6 — Cập nhật backend với domain thật

```bash
cd backend
sam deploy --parameter-overrides \
  FrontendUrl=https://<DistributionDomainName> \
  ImageCookieKeyPairId=<PublicKeyId>
```

Bước này cập nhật Cognito callback, CORS và key pair dùng để ký cookie. Nếu đã đổi
`OriginVerify` hoặc tham số khác ở bước 2, truyền lại đúng giá trị để stack không
bị lệch.

### Bước 7 — Build và deploy frontend

Sửa `collaborative-note/.env.production`:

```text
NEXT_PUBLIC_API_URL=https://<DistributionDomainName>/api
NEXT_PUBLIC_ASSET_BASE=https://<DistributionDomainName>
NEXT_PUBLIC_COGNITO_DOMAIN=https://<CognitoHostedUiDomain>
NEXT_PUBLIC_COGNITO_CLIENT_ID=<UserPoolClientId>
```

Sửa `collaborative-note/scripts/deploy.sh` cho đúng bucket và distribution, sau đó:

```bash
cd collaborative-note
# Git Bash: npm install
# PowerShell: npm.cmd install
npm install
npm run build
bash scripts/deploy.sh
```

### Bước 8 — Tạo user test

```bash
aws cognito-idp admin-create-user --user-pool-id <UserPoolId> \
  --username alice@example.com \
  --user-attributes Name=email,Value=alice@example.com Name=email_verified,Value=true \
  --message-action SUPPRESS

aws cognito-idp admin-set-user-password --user-pool-id <UserPoolId> \
  --username alice@example.com --password 'TestPass123' --permanent
```

Làm tương tự cho `bob@example.com`. Dùng đúng password với `PASSWORD` trong
`backend/scripts/smoke-test.mjs` (hiện là `TestPass123`).

### Bước 9 — Mở ứng dụng

Mở `https://<DistributionDomainName>/`, đăng nhập bằng user vừa tạo. Nếu trang
trắng hoặc 403, xem lại WAF/behavior và bucket policy trước khi debug code.

### Bước 10 — Chạy kiểm thử tự động

Chạy từ repo root:

```bash
cd ../..
node backend/scripts/smoke-test.mjs
```

Sửa các hằng số ở đầu file (`API`, `CF`, `CLIENT_ID`) cho khớp stack của bạn.
Kết quả mong đợi: toàn bộ assert PASS.
