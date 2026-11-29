---
title: "Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Tuần 5: Cache, Cognito & JWT

### Mục tiêu tuần 5:

- Hoàn thiện cache và invalidation.
- Cognito, PKCE, JWT authorizer.
- Cách ly dữ liệu giữa hai người dùng.

### Công việc trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Cache & invalidation** <br> - HTML no-cache, asset hash immutable. <br> - `s3 sync` bỏ qua file không đổi nên metadata không đổi. | 12/10/2026 | 12/10/2026 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html |
| 2 | **Cognito** <br> - Tạo user pool, app client không secret, Hosted UI domain. <br> - Khai báo callback có và không có dấu `/`. | 13/10/2026 | 13/10/2026 | https://docs.aws.amazon.com/cognito/latest/developerguide/ |
| 3 | **PKCE login** <br> - Sinh verifier/challenge, redirect Hosted UI. <br> - Đổi code lấy token, lưu sessionStorage, refresh. | 14/10/2026 | 14/10/2026 | https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html |
| 4 | **JWT authorizer** <br> - Gắn authorizer cho HTTP API, lấy `sub` làm ownerId. <br> - Test 401 khi thiếu/sai token. | 15/10/2026 | 15/10/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html |
| 5 | **Cách ly người dùng** <br> - Sửa CORS và callback mismatch. <br> - Test 2 tài khoản: không đọc được note của nhau. | 16/10/2026 | 16/10/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html |

### Kết quả đạt được:

- Đăng nhập bằng Cognito chạy end-to-end.
- API trả 401 trước khi vào Lambda nếu thiếu token.
- Hai user không thấy dữ liệu của nhau.

---

👉 **Kết luận:** Xác thực và cách ly dữ liệu hoàn chỉnh, làm nền cho mọi tính năng sau.
