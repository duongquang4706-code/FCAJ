---
title: "Kiến trúc & luồng dữ liệu"
date: 2026-11-11
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

# Kiến trúc & luồng dữ liệu

### Sơ đồ

![Kiến trúc NoteCollab](/images/2-Proposal/notecollab-architecture.png)

### Dịch vụ và lý do chọn

| Dịch vụ                  | Vai trò                                     | Lý do chọn                                    |
| ------------------------ | ------------------------------------------- | --------------------------------------------- |
| AWS WAF                  | Lọc bot/scan, rate-limit theo IP            | Có sẵn rule quản lý, gắn trực tiếp CloudFront |
| CloudFront               | CDN, HTTPS, định tuyến 3 nhánh              | TLS miễn phí, cache edge, OAC, gắn WAF        |
| Amazon S3                | Frontend tĩnh và ảnh                        | Rẻ, bền, bucket private + OAC                 |
| Amazon Cognito           | Đăng nhập, phát JWT                         | Không phải tự viết auth, có Hosted UI         |
| API Gateway (HTTP API)   | Cửa vào API, JWT authorizer, throttle       | Rẻ hơn REST API, authorizer tích hợp          |
| AWS Lambda               | Nghiệp vụ (một router)                      | Scale-to-zero, không trả tiền khi rảnh        |
| Amazon DynamoDB          | Note, thành viên, nhóm, phiên bản, presence | On-demand, một bảng, TTL                      |
| CloudWatch               | Logs, metrics, alarm, dashboard             | Tích hợp sẵn, không cần agent                 |
| AWS Budgets              | Cảnh báo chi phí                            | Chốt chặn ngân sách                           |
| AWS SAM + CloudFormation | Hạ tầng là code                             | Backend và edge dựng lại được                 |

### Luồng dữ liệu

**1. Trang tĩnh**

Người dùng mở `/` → CloudFront (sau WAF) → S3 lấy `index.html` qua OAC. Function
`viewer-request` thêm `index.html` cho đường dẫn kiểu thư mục và bỏ tiền tố
`/api`, `/img`.

**2. Đăng nhập**

Bấm đăng nhập → Cognito Hosted UI → quay lại `/auth/callback` kèm `code` → đổi
lấy `id_token` bằng PKCE (không có client secret).

**3. Gọi API**

Trình duyệt gọi `https://<cloudfront>/api/...` kèm `Authorization: Bearer`.
CloudFront thêm header `X-Origin-Verify` rồi chuyển tới API Gateway. API Gateway
kiểm JWT (sai/thiếu → 401, không vào Lambda). Lambda kiểm quyền trên note rồi
đọc/ghi DynamoDB.

**4. Ảnh**

Xin `POST /notes/{id}/images` → presigned PUT (5 phút) → trình duyệt PUT thẳng lên
S3. Khi xem, `GET /img/<noteId>/<file>` đi qua CloudFront; thiếu signed cookie → 403.

**5. Vận hành**

Lambda ghi log/metrics; 5 alarm theo dõi lỗi, độ trễ, throttle; WAF ghi metrics
theo rule.

### Mô hình dữ liệu (một bảng)

| Item                              | PK             | SK                           |
| --------------------------------- | -------------- | ---------------------------- |
| Note (kèm HTML)                   | `NOTE#<id>`    | `META`                       |
| Thành viên trực tiếp              | `NOTE#<id>`    | `MEMBER#<email>`             |
| Index "chia sẻ cho tôi"           | `USER#<email>` | `SHARE#<id>`                 |
| Phiên bản                         | `NOTE#<id>`    | `VER#<6 chữ số>`             |
| Presence (TTL 45 s)               | `NOTE#<id>`    | `PRESENCE#<email>`           |
| Nhóm / thành viên / note của nhóm | `GROUP#<gid>`  | `META` / `MEMBER#` / `NOTE#` |
| Index "nhóm của tôi"              | `USER#<email>` | `GROUP#<gid>`                |

GSI1 (`OWNER#<sub>` + `updatedAt#<id>`) lấy danh sách note của mình mà không scan.

### Cơ chế bảo vệ

- S3 chặn public; chỉ CloudFront đọc qua OAC với điều kiện `AWS:SourceArn`.
- JWT kiểm tại biên; `ownerId` lấy từ `sub`, không tin client.
- Quyền note: chủ → thành viên trực tiếp → nhóm (role cao nhất thắng).
- Ảnh: signed cookie (key group), trần 2 MB, allowlist content-type.
- WAF: 3 managed rule group + rate-limit; rule `SizeRestrictions_BODY` hạ về Count
  để không chặn lưu note lớn.
- Gọi thẳng `execute-api` bị chặn bởi header `X-Origin-Verify`.
- Giới hạn: title 200 ký tự, content 100 KB, gateway 10 req/s (burst 20).
