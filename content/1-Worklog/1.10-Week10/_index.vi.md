---
title: "Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

# Tuần 10: Nhóm chia sẻ

### Mục tiêu tuần 10:

- Nhóm chia sẻ (team workspace).
- Sửa các lỗi phát sinh khi dùng dữ liệu cũ.

### Công việc trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Mô hình nhóm** <br> - `GROUP#gid/META`, `MEMBER#email`, `NOTE#id`. <br> - Index ngược `USER#email/GROUP#gid`. | 16/11/2026 | 16/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 2 | **Quyền nhóm** <br> - Note giữ `groupRoles {gid: role}`. <br> - resolveAccess: chủ → member → nhóm, lấy role cao nhất. | 17/11/2026 | 17/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 3 | **API nhóm** <br> - Tạo/xoá nhóm, thêm/bỏ thành viên. <br> - gid 32 ký tự hex (không dùng UUID). | 18/11/2026 | 18/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| 4 | **Sửa lỗi map lồng** <br> - `SET groupRoles.gid` lỗi khi map chưa có. <br> - Đọc trước, chọn `SET #m.#g` hoặc `SET #m`, retry. | 19/11/2026 | 19/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html |
| 5 | **Dọn nhóm & UI** <br> - Xoá index khi xoá nhóm, tránh "nhóm ma". <br> - Panel Nhóm: tạo, thêm người, chia sẻ note cho nhóm. | 20/11/2026 | 20/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |

### Kết quả đạt được:

- Nhóm hoạt động: thêm người là thấy note ngay.
- Không fan-out quyền, không lệch dữ liệu.
- Dữ liệu cũ vẫn xử lý được.

---

👉 **Kết luận:** Nhóm chia sẻ hoàn chỉnh: chia sẻ theo nhóm mà không phải cấp quyền từng note.
