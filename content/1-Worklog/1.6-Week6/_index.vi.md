---
title: "Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

# Tuần 6: Editor, autosave, xung đột

### Mục tiêu tuần 6:

- Editor Tiptap, autosave, xử lý xung đột trên UI.
- Giữ trải nghiệm soạn thảo mượt, không nhảy con trỏ.

### Công việc trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Tiptap** <br> - Cài editor, `immediatelyRender: false` cho static export. <br> - Toolbar cần `shouldRerenderOnTransaction`. | 19/10/2026 | 19/10/2026 | https://tiptap.dev/docs |
| 2 | **Autosave** <br> - Debounce 800ms, trạng thái đang lưu/đã lưu/lỗi. <br> - Nút "Lưu ngay" khi cần. | 20/10/2026 | 20/10/2026 | https://react.dev/reference/react/useEffect |
| 3 | **Xung đột trên UI** <br> - Nhận 409, hiện banner, tải bản mới nhất. <br> - Cho người dùng chọn giữ bản của mình. | 21/10/2026 | 21/10/2026 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409 |
| 4 | **Sửa lỗi con trỏ** <br> - Không gọi setContent sau mỗi autosave. <br> - Chỉ nạp lại khi `docKey` đổi. | 22/10/2026 | 22/10/2026 | https://tiptap.dev/docs |
| 5 | **Hoàn thiện editor** <br> - Toolbar đầy đủ, CSS cho nội dung note. <br> - Test 2 tab, xác nhận không ghi đè im lặng. | 23/10/2026 | 23/10/2026 | https://tiptap.dev/docs |

### Kết quả đạt được:

- Editor soạn thảo mượt, tự lưu sau 0,8 giây.
- Xung đột hiện rõ cho người dùng, không mất dữ liệu.
- Không còn lỗi nhảy con trỏ khi lưu.

---

👉 **Kết luận:** Editor và autosave hoàn chỉnh: trải nghiệm soạn thảo và an toàn dữ liệu đạt mức dùng được.
