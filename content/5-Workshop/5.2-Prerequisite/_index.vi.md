---
title: "Điều kiện tiên quyết"
date: 2026-11-11
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

# Điều kiện tiên quyết

### Tài khoản AWS

- Một tài khoản AWS (Free plan hoặc Paid plan đều được).
- Region backend: **`ap-southeast-1`** (Singapore). Lớp edge (CloudFront + WAF)
  tạo ở **`us-east-1`** vì WAF scope `CLOUDFRONT` bắt buộc ở đó.
- Quyền cần có: CloudFormation, IAM, Lambda, API Gateway, DynamoDB, S3,
  CloudFront, Cognito, CloudWatch, SNS, WAF, SSM, Budgets.
  `AdministratorAccess` cho tài khoản học là đủ; đừng dùng root.
- Nên bật **MFA** cho root và tạo user admin riêng.

### Công cụ trên máy

| Công cụ | Phiên bản | Dùng để |
|---|---|---|
| AWS CLI v2 | mới nhất | tạo/kiểm tra tài nguyên |
| AWS SAM CLI | mới nhất | build & deploy backend |
| Node.js | 22.x | Lambda runtime và frontend |
| npm | đi kèm Node | cài dependency, build |
| Git | bất kỳ | lấy mã nguồn |
| Docker | tuỳ chọn | DynamoDB Local khi chạy offline |
| Bash hoặc PowerShell | — | chạy lệnh |

Kiểm tra nhanh:

```bash
aws --version
sam --version
node -v
npm -v
aws sts get-caller-identity
```

### Cấu hình AWS CLI

```bash
aws configure set region ap-southeast-1
aws configure list
```

Nếu tài khoản mới bị chặn region bởi SCP, xem lại chính sách của tổ chức trước
khi làm; lỗi sẽ có chuỗi `explicit deny in a service control policy`.

### Chi phí và ngân sách

- Bật **AWS Budgets** trước khi deploy. WAF tốn khoảng 9 USD/tháng.
- Đặt ngưỡng cảnh báo thấp (ví dụ 15 USD) để biết sớm.
- Mọi tài nguyên đều xoá được ở phần Clean-up; đừng để quên.

### Tài khoản test

Sau khi deploy, tạo **2 user** trong Cognito (ví dụ `alice@example.com` và
`bob@example.com`) để thử chia sẻ và cách ly dữ liệu. Không dùng email thật nếu
bạn định công khai báo cáo.

### Thời gian chờ cần biết

- CloudFront distribution tạo lần đầu: **5–10 phút**.
- Sau khi sửa function/behavior: vài phút để trạng thái `Deployed`.
- Cognito user mới có hiệu lực ngay, nhưng phải đăng nhập lại nếu đổi mật khẩu.
