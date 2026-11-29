---
title: "Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

# Tuần 3: DynamoDB & CRUD API

### Mục tiêu tuần 3:

- Dựng bảng DynamoDB và API CRUD.
- Viết router Lambda, kiểm tra dữ liệu đầu vào.
- Chạy được ở local trước khi deploy.

### Công việc trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Thiết kế bảng** <br> - Chốt PK/SK (`NOTE#id`, `META`) và GSI1 (`OWNER#sub`). <br> - Khai báo bảng on-demand bằng SAM. | 28/09/2026 | 28/09/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 2 | **Router Lambda** <br> - Tách handler, helper `json()`, đọc claim từ event. <br> - Khung switch theo routeKey. | 29/09/2026 | 29/09/2026 | https://docs.aws.amazon.com/lambda/latest/dg/ |
| 3 | **POST/GET notes** <br> - Tạo note với ownerId từ `sub`, validate title. <br> - Danh sách note theo GSI1, mới nhất trước. | 30/09/2026 | 30/09/2026 | https://docs.aws.amazon.com/lambda/latest/dg/ |
| 4 | **PUT/DELETE** <br> - Cập nhật note, tăng `version`, soft delete. <br> - Kiểm tra quyền chủ sở hữu ở server. | 01/10/2026 | 01/10/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html |
| 5 | **Chạy local** <br> - DynamoDB Local trong Docker + sam local start-api. <br> - Test CRUD bằng curl, sửa lỗi encoding trên Windows. | 02/10/2026 | 02/10/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html |

### Kết quả đạt được:

- Bảng DynamoDB và API CRUD chạy ở local.
- Mọi truy vấn đều scope theo ownerId, không scan.
- Biết các lỗi encoding khi build trên Windows.

---

👉 **Kết luận:** Nền tảng backend hoàn thành, sẵn sàng deploy và nối frontend.
