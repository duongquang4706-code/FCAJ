---
title: "Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

# Tuần 8: Presence & lịch sử phiên bản

### Mục tiêu tuần 8:

- Ổn định phần chia sẻ, xử lý email và edge case.
- Presence polling + lịch sử phiên bản.

### Công việc trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Chuẩn hoá email** <br> - Lowercase email khi mời và khi so khớp. <br> - Test user chưa từng đăng nhập vẫn được mời. | 02/11/2026 | 02/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 2 | **Presence: thiết kế** <br> - Item `PRESENCE#email` có `ttl` 45 giây. <br> - Poll 10 giây, gộp ghi + đọc vào một request. | 03/11/2026 | 03/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 3 | **Presence: API** <br> - `POST /presence` trả danh sách người đang mở. <br> - `DELETE` khi rời note; lọc `ttl > now`. | 04/11/2026 | 04/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 4 | **Lịch sử phiên bản** <br> - Ghi `VER#000012` mỗi lần lưu, giữ 30 bản. <br> - Dọn bản cũ khi đọc danh sách. | 05/11/2026 | 05/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 5 | **Khôi phục & UI** <br> - Restore tạo phiên bản mới, không xoá lịch sử. <br> - Panel Lịch sử: xem trước và khôi phục. | 06/11/2026 | 06/11/2026 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409 |

### Kết quả đạt được:

- Presence hiển thị đúng người đang mở, tự hết hạn.
- Lịch sử 30 bản, xem trước và khôi phục được.
- Khôi phục không phá lịch sử cũ.

---

👉 **Kết luận:** Presence và lịch sử hoàn chỉnh: biết ai đang mở và khôi phục được bản cũ.
