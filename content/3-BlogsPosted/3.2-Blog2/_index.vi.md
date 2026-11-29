---
title: "Blog 2 - Serverless rẻ vì kiến trúc, không phải vì hạn mức miễn phí"
date: 2026-11-27
weight: 2
chapter: false
---

# Blog 2: Serverless rẻ vì kiến trúc, không phải vì hạn mức miễn phí

### Bài đăng

- **Cộng đồng:** AWS Study Group VN (Facebook)
- [**Link:**](https://www.facebook.com/groups/awsstudygroupfcj/posts/2350185095746449)

### Nội dung chính

- Đơn giá lấy từ Price List API, không chép bảng giá: API Gateway 1,25 USD/triệu request, Lambda 0,20 USD/triệu.
- Nếu bỏ toàn bộ free tier: 1/10/100 người dùng tốn khoảng 0,50 / 0,53 / 0,78 USD/tháng — chủ yếu là chi phí cố định.
- Phân biệt free tier vĩnh viễn (Lambda, CloudFront, CloudWatch 10 alarm) với free tier 12 tháng (API Gateway, S3).
- Ba khoản dễ làm hoá đơn tăng: CloudWatch Logs ingest, CloudFront truyền ra, DynamoDB on-demand không có free tier request.
- WAF là khoản cố định lớn nhất khi mở cho người ngoài: 9 USD/tháng (ACL + 4 rule), đúng lúc mới bật.
- Kết luận: rẻ không có nghĩa là miễn phí, và rẻ không có nghĩa là an toàn.

### Điều học được

- Ước tính chi phí phải dựa trên đơn giá thật và mức dùng thật.
- Ở quy mô nhỏ, chi phí cố định quyết định hoá đơn.
- Thêm dịch vụ bảo mật là quyết định chi phí, không chỉ kỹ thuật.
