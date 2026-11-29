---
title: "Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

# Tuần 9: Ảnh đính kèm

### Mục tiêu tuần 9:

- Hoàn thiện presence trên UI.
- Ảnh đính kèm qua S3 private.
- Kiểm soát kích thước và loại file.

### Công việc trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Presence UI** <br> - Badge người đang mở, dấu ✎ khi đang gõ. <br> - Dừng poll và xoá presence khi rời note. | 09/11/2026 | 09/11/2026 | https://developer.mozilla.org/en-US/docs/Web/API/setInterval |
| 2 | **Presign ảnh** <br> - `POST /images` trả URL PUT 5 phút. <br> - Chặn > 2 MB và content-type lạ. | 10/11/2026 | 10/11/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html |
| 3 | **Hiển thị ảnh** <br> - `GET /images/{file}` 302 sang URL đã ký. <br> - Kiểm lại dung lượng bằng HeadObject. | 11/11/2026 | 11/11/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html |
| 4 | **Editor ảnh** <br> - Nút 🖼, input file ẩn, trạng thái đang tải. <br> - Chèn `<img>` vào nội dung, autosave lưu HTML. | 12/11/2026 | 12/11/2026 | https://tiptap.dev/docs |
| 5 | **Kiểm thử ảnh** <br> - Upload → 302 → tải đúng bytes. <br> - S3 trực tiếp 403; lifecycle xoá ảnh mồ côi sau 1 năm. | 13/11/2026 | 13/11/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html |

### Kết quả đạt được:

- Ảnh chèn được vào note, tải lên thẳng S3.
- Bucket private, không lộ dữ liệu qua S3.
- Giới hạn 2 MB và loại file được kiểm ở server.

---

👉 **Kết luận:** Tính năng ảnh hoàn chỉnh, không làm phình DynamoDB.
