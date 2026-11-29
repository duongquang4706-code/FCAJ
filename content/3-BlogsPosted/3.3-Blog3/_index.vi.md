---
title: "Blog 3 - S3 private + CloudFront: 5 lỗi 403 và 3 bẫy khi đưa API vào cùng domain"
date: 2026-11-28
weight: 3
chapter: false
---

# Blog 3: S3 private + CloudFront: 5 lỗi 403 và 3 bẫy khi đưa API vào cùng domain

### Bài đăng

- **Cộng đồng:** AWS Study Group VN (Facebook)
- **Ngày đăng:** 28/11/2026
- [**Link:**](https://www.facebook.com/groups/awsstudygroupfcj/posts/2352385302193095)

### Nội dung chính

- Năm lỗi 403 khi đưa static site lên S3 private: thiếu rewrite `index.html`, 2 stage của function, metadata của `s3 sync`, invalidation, endpoint OAC.
- Ba bẫy khi thêm API/ảnh vào cùng distribution: Host header làm API Gateway trả 403, trùng đường dẫn `/notes`, signed cookie.
- Cách sửa từng lỗi kèm lệnh và mã function thật.
- Bảng chẩn đoán theo header: `x-amz-cf-id` là CloudFront, `x-amzn-*` là API Gateway, `Server: AmazonS3` là S3.
- Bài học: thêm origin vào CloudFront không tự bịt đường cũ; `no-cache` ở origin không đủ nếu Cache Policy có Minimum TTL > 0.

### Điều học được

- AccessDenied không nói gì; phải kiểm tra theo tầng.
- Header của response cho biết tầng nào đang trả lỗi.
- OAC, cache và function là ba thứ dễ sai nhất khi tự dựng CloudFront.
