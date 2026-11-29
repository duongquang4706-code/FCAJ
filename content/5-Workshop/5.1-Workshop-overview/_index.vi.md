---
title: "Tổng quan Workshop"
date: 2026-11-11
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# Tổng quan Workshop

### Bạn sẽ xây gì

Một ứng dụng ghi chú cộng tác chạy thật trên AWS: đăng nhập bằng Cognito, tạo và
soạn ghi chú có định dạng, tự lưu, phát hiện xung đột, chia sẻ theo từng ghi chú
và theo nhóm, đính kèm ảnh, xem lại lịch sử phiên bản.

Toàn bộ chạy trên dịch vụ serverless: không có server nào chạy thường trực, chi
phí tỉ lệ với mức dùng, và hạ tầng dựng lại được bằng code.

### Bạn sẽ học được

- Ghép một SPA tĩnh với backend serverless qua CloudFront (3 behavior).
- Xác thực bằng Cognito Hosted UI + PKCE và JWT authorizer ở API Gateway.
- Thiết kế DynamoDB một bảng, có GSI và TTL.
- Xử lý xung đột bằng `version` + `ConditionExpression` (409).
- Phân quyền theo từng note và theo nhóm, kiểm ở server.
- Ảnh: presigned URL để upload, signed cookie để xem.
- Giám sát bằng CloudWatch (logs, metrics, 5 alarm), chặn lạm dụng bằng WAF.

### Kiến trúc trong một đoạn

Người dùng vào CloudFront (đã qua WAF). Trang tĩnh lấy từ S3 private qua OAC;
API gọi `/api/*` chuyển tới API Gateway, JWT được kiểm tại biên rồi mới vào
Lambda; dữ liệu nằm trong DynamoDB. Ảnh đi đường riêng: upload thẳng lên S3 bằng
presigned URL, xem qua `/img/*` với signed cookie.

### Thời lượng và cách học

- Khoảng **2–3 giờ** nếu làm liền mạch, chưa tính thời gian chờ CloudFront.
- Nên làm đúng thứ tự: điều kiện tiên quyết → kiến trúc → lab → kiểm thử → dọn dẹp.
- Mỗi bước đều có lệnh kiểm tra; đừng sang bước sau khi bước trước chưa đạt.

### Chi phí

Với cấu hình trong workshop (có WAF), chi phí khoảng **9 USD/tháng**, chủ yếu là
WAF. Nếu bỏ WAF (chỉ học nội bộ) thì gần như chỉ còn vài cent. Chi tiết ở phần
Cost của Proposal.

### Không nằm trong phạm vi

- Cộng tác realtime bằng WebSocket/CRDT (presence chỉ là polling 10 giây).
- Ứng dụng mobile native, thông báo push.
- Đa tổ chức, SSO doanh nghiệp, đa region.
