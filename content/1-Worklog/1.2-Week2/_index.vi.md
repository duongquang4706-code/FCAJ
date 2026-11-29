---
title: "Tuần 2"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# Tuần 2: Dịch vụ AWS cốt lõi & kiến trúc

### Mục tiêu tuần 2:

- Nắm dịch vụ cốt lõi sẽ dùng: S3, CloudFront, API Gateway, Lambda, DynamoDB, Cognito.
- Hiểu luồng xác thực JWT và mô hình dữ liệu single-table.
- Vẽ kiến trúc và viết bản proposal nháp.

### Công việc trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **S3 & CloudFront** <br> - Bucket private, khái niệm OAC thay OAI. <br> - CDN, cache, chứng chỉ TLS mặc định. | 21/09/2026 | 21/09/2026 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html |
| 2 | **API Gateway & Lambda** <br> - So sánh HTTP API và REST API (giá, authorizer). <br> - Lambda Node 22, scale-to-zero, biến môi trường. | 22/09/2026 | 22/09/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html |
| 3 | **DynamoDB** <br> - On-demand, PK/SK, GSI1. <br> - Lý do chọn một bảng thay vì nhiều bảng. | 23/09/2026 | 23/09/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 4 | **Cognito & JWT** <br> - User pool, Hosted UI, authorization code + PKCE. <br> - Claim sub/email dùng làm ownerId. | 24/09/2026 | 24/09/2026 | https://docs.aws.amazon.com/cognito/latest/developerguide/ |
| 5 | **Thiết kế & proposal** <br> - Vẽ sơ đồ kiến trúc, chốt luồng dữ liệu. <br> - Viết proposal nháp: vấn đề, phạm vi, kiến trúc, chi phí. | 25/09/2026 | 25/09/2026 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/ |

### Kết quả đạt được:

- Hiểu rõ vai trò từng dịch vụ và lý do chọn.
- Có sơ đồ kiến trúc và bản proposal đầu tiên.
- Chốt mô hình dữ liệu single-table với GSI1.

---

👉 **Kết luận:** Chốt được kiến trúc và kế hoạch triển khai cho các tuần sau.
