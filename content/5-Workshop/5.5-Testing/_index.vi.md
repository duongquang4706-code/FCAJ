---
title: "Kiểm thử & đo lường"
date: 2026-11-11
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

# Kiểm thử & đo lường

### Ma trận kiểm thử chức năng

| Trường hợp | Cách làm | Kết quả mong đợi |
|---|---|---|
| Tạo/sửa/xoá note | UI hoặc `POST/PUT/DELETE` | 201 / 200 / 204 |
| Tự lưu | Gõ rồi dừng 0,8 giây | Trạng thái "Đã lưu", version tăng |
| Xung đột | 2 tab cùng sửa, lưu tab cũ sau | **409** + bản mới nhất |
| Cách ly dữ liệu | Đăng nhập 2 user | Không thấy note của nhau |
| Viewer | Mời viewer rồi thử sửa | **403 READ_ONLY** |
| Chia sẻ nhóm | Thêm người vào nhóm | Người mới thấy note ngay |
| Ảnh | Xin presigned URL với size <= 2 MB, rồi > 2 MB | 200, rồi **413** |
| Ảnh không cookie | Mở URL `/img/...` trực tiếp | **403** |
| Phiên bản | Sửa 3 lần, mở Lịch sử | 3 bản, khôi phục tạo bản mới |
| Rate limit | 60 request song song | Một phần nhận **503** |

> Với ảnh, `POST /notes/{id}/images` trả **413** nếu `size` khai báo > 2 MB.
> Presigned PUT không tự giới hạn size, nên nếu cố upload file lớn hơn, lần
> GET/HEAD sau đó sẽ trả **413**.

### Kiểm thử tự động

Chạy từ repo root:

```bash
node backend/scripts/smoke-test.mjs
```

Bộ test đăng nhập thật bằng Cognito, chạy qua API thật và dọn dẹp sau khi xong:
note, phiên bản, presence, nhóm, ảnh, quyền, xoá. Mục tiêu: toàn bộ PASS. Script
dùng `PASSWORD = "TestPass123"`; tạo user test với đúng password này.

### Logs

- Log group: `/aws/lambda/<tên hàm>`; retention **7 ngày**.
- Git Bash tự đổi `/aws/...` thành đường dẫn Windows; đặt biến này trước:

```bash
export MSYS_NO_PATHCONV=1
```

- Xem lỗi gần nhất:

```bash
aws logs filter-log-events --region ap-southeast-1 \
  --log-group-name /aws/lambda/<ten-ham> \
  --filter-pattern "ERROR" --max-items 20
```

- Log có `requestId` để đối chiếu với response header `x-amzn-RequestId` (API
  Gateway) khi cần tracing.

### Metrics và alarm

| Alarm | Metric | Ý nghĩa |
|---|---|---|
| `Lambda errors` | `AWS/Lambda Errors` | Hàm ném lỗi |
| `Unhandled errors` | metric filter trên log | Lỗi không bắt được |
| `API 5xx` | `AWS/ApiGateway 5xx` | Server trả lỗi (metric của HTTP API) |
| `Lambda latency p95` | `Duration p95` | Hàm chậm bất thường |
| `DynamoDB throttles` | `ThrottledRequests` | Bảng bị throttle |

Dashboard `notecollab-dev` gom request/4xx/5xx, invocation, duration và throttle.

### Thử alarm thật

Làm theo `docs/monitoring-runbook.md`. Tóm tắt:

1. Bật `FORCE_ERROR=1` trên Lambda (console hoặc CLI). Nếu dùng CLI, truyền
   **đầy đủ** các biến môi trường hiện có, không chỉ `FORCE_ERROR`.
2. Gọi `/hello` vài lần → hàm ném lỗi → alarm chuyển `ALARM`.
3. Kiểm tra email từ SNS.
4. Khôi phục đầy đủ biến môi trường (bỏ `FORCE_ERROR`) → alarm về `OK`.

> `sam deploy` **không** tự set `FORCE_ERROR`; template không khai báo biến này.
> Dùng lệnh trong runbook.

### WAF

- Xem `BlockedRequests` theo rule trong CloudWatch.
- Gửi payload khớp managed rule (ví dụ chuỗi `<script>` trong query parameter) và
  kiểm tra `BlockedRequests` / sampled requests. Một chuỗi "giống XSS" bất kỳ
  không đảm bảo bị chặn.
- Thử lưu note lớn hơn 8 KB → phải thành công (rule `SizeRestrictions_BODY` đã hạ
  về Count).

### Hiệu năng

- p95 mục tiêu dưới 300 ms với payload nhỏ.
- Ghi nhận thời gian cold start của Lambda lần đầu sau khi deploy.
