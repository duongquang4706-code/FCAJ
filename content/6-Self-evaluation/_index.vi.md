---
title: "Tự đánh giá"
date: 2026-11-11
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

# Tự đánh giá

Trong thời gian thực tập từ 14/09/2026 đến 14/12/2026, em đã xây dựng NoteCollab
end-to-end trên AWS và học cách thiết kế, triển khai, vận hành và kiểm soát chi
phí một hệ thống cloud thực tế.

| STT | Tiêu chí             | Mô tả                                           | Tốt | Khá | Trung bình |
| --- | -------------------- | ----------------------------------------------- | --- | --- | ---------- |
| 1   | Kiến thức chuyên môn | Kiến trúc cloud, SAM, Lambda, DynamoDB, Cognito | ✅  | ☐   | ☐          |
| 2   | Khả năng tự học      | Tiếp thu dịch vụ AWS và công cụ mới nhanh       | ✅  | ☐   | ☐          |
| 3   | Tính chủ động        | Tìm việc mà không chờ hướng dẫn                 | ✅  | ☐   | ☐          |
| 4   | Trách nhiệm          | Hoàn thành đúng hạn, đảm bảo chất lượng         | ☐   | ✅  | ☐          |
| 5   | Kỷ luật              | Tuân thủ lịch trình và quy định                 | ☐   | ✅  | ☐          |
| 6   | Tư duy cầu tiến      | Tiếp nhận phản hồi và cải thiện                 | ☐   | ✅  | ☐          |
| 7   | Giao tiếp            | Trình bày và báo cáo rõ ràng                    | ☐   | ☐   | ✅         |
| 8   | Làm việc nhóm        | Phối hợp hiệu quả với người khác                | ☐   | ☐   | ✅         |
| 9   | Tác phong            | Tôn trọng đồng nghiệp và môi trường             | ✅  | ☐   | ☐          |
| 10  | Giải quyết vấn đề    | Nhận diện vấn đề và đề xuất giải pháp           | ✅  | ☐   | ☐          |
| 11  | Đóng góp             | Hiệu quả công việc và ý tưởng                   | ✅  | ☐   | ☐          |
| 12  | Tổng thể             | Đánh giá chung                                  | ✅  | ☐   | ☐          |

### Cần cải thiện

- **Quản lý thời gian:** ước lượng công việc theo giờ và chừa buffer cho thời
  gian chờ CloudFront (5–10 phút mỗi lần deploy), tránh dồn việc vào cuối tuần.
- **Giao tiếp:** hỏi sớm khi bị chặn (quyền, region, SCP) và báo tiến độ ngắn mỗi
  ngày, thay vì im lặng cho tới khi xong.
- **Kỷ luật kiểm thử:** viết test cùng lúc với tính năng; bộ smoke test có nhưng
  được thêm khá muộn, nên vài lỗi chỉ phát hiện khi test tay.
- **Cập nhật tài liệu:** ghi lại thay đổi kiến trúc và dịch vụ mới ngay khi làm,
  không để dồn tới cuối đợt.
- **Kiểm soát phạm vi:** không nhận thêm việc sát hạn (WAF, hạ tầng edge); chia
  nhỏ và chốt phạm vi sớm hơn.
