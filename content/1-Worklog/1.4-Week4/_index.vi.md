---
title: "Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

# Tuần 4: Chống ghi đè & frontend tĩnh

### Mục tiêu tuần 4:

- Hoàn thiện API: chống ghi đè bằng `version`.
- Frontend tĩnh trên S3 + CloudFront.
- Xử lý lỗi 403 đầu tiên của CloudFront.

### Công việc trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Chống ghi đè** <br> - `expectedVersion` + ConditionExpression ở DynamoDB. <br> - Version lệch trả 409 kèm bản mới nhất. | 05/10/2026 | 05/10/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html |
| 2 | **Kiểm thử backend** <br> - Test helper bằng `node --test`. <br> - Bộ test curl cho các route, đúng mã trạng thái. | 06/10/2026 | 06/10/2026 | https://nodejs.org/api/test.html |
| 3 | **Next.js static export** <br> - Scaffold app, `output: "export"`, `trailingSlash: true`. <br> - Build ra thư mục `out/`. | 07/10/2026 | 07/10/2026 | https://nextjs.org/docs/app/building-your-application/deploying/static-exports |
| 4 | **S3 + CloudFront** <br> - Sync `out/` lên bucket private, tạo distribution + OAC. <br> - Bucket policy chỉ cho distribution đọc. | 08/10/2026 | 08/10/2026 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html |
| 5 | **Sửa 403** <br> - `/notes/` lỗi vì thiếu `index.html`; viết function rewrite. <br> - Gặp lỗi 2 stage DEVELOPMENT/LIVE và ETag. | 09/10/2026 | 09/10/2026 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cloudfront-functions.html |

### Kết quả đạt được:

- 409 hoạt động đúng khi hai tab cùng sửa.
- Frontend tĩnh chạy trên CloudFront.
- Hiểu vòng đời function và cách publish.

---

👉 **Kết luận:** API hoàn thiện và frontend tĩnh chạy được; lần đầu chạm OAC và CloudFront Function.
