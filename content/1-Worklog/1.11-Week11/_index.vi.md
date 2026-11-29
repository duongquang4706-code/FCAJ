---
title: "Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Tuần 11: Giám sát, WAF & hạ tầng edge

### Mục tiêu tuần 11:

- Giám sát, rate limit, chi phí.
- Đưa edge layer vào CloudFormation, bật WAF.
- Chuyển domain, chạy kiểm thử cuối.

### Công việc trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Giám sát** <br> - 5 alarm, dashboard, log retention 7 ngày. <br> - Metric filter bắt lỗi không xử lý. | 23/11/2026 | 23/11/2026 | https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ |
| 2 | **Rate limit & giới hạn** <br> - 10 req/s, burst 20; title 200 ký tự, content 100 KB. <br> - Test 60 request song song, nhận 503. | 24/11/2026 | 24/11/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html |
| 3 | **Chi phí** <br> - Đối chiếu bảng giá, viết tài liệu chi phí. <br> - Rà hoá đơn, đặt budget, ước tính 1/10/100 user. | 25/11/2026 | 25/11/2026 | https://calculator.aws/ |
| 4 | **WAF & bỏ allowlist** <br> - Managed rules + rate-limit theo IP. <br> - Hạ `SizeRestrictions_BODY` về Count để không chặn note lớn. | 26/11/2026 | 26/11/2026 | https://docs.aws.amazon.com/waf/latest/developerguide/ |
| 5 | **Edge IaC & cutover** <br> - Stack CloudFormation: CloudFront, WAF, function, OAC, key group. <br> - Signed cookie cho ảnh, đổi domain, smoke test 33/33. | 27/11/2026 | 27/11/2026 | https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-cloudfront-distribution.html |

### Kết quả đạt được:

- Hệ thống có cảnh báo, rate limit và WAF.
- Toàn bộ edge layer dựng lại được bằng CloudFormation.
- Ảnh yêu cầu signed cookie; gọi thẳng S3/API bị chặn.
- Smoke test 33/33 trên domain mới.

---

👉 **Kết luận:** Hệ thống chạy production ở mức đồ án: có giám sát, bảo mật và hạ tầng là code.
