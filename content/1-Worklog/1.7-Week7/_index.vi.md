---
title: "Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

# Tuần 7: Chia sẻ & phân quyền

### Mục tiêu tuần 7:

- Chia sẻ note, phân quyền viewer/editor.
- Kiểm quyền ở server, không chỉ ẩn nút.
- Dọn dẹp quyền khi thu hồi hoặc xoá note.

### Công việc trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Mô hình chia sẻ** <br> - Hai item: `MEMBER#email` trên note, `SHARE#id` trên user. <br> - Ghi bằng một TransactWrite. | 26/10/2026 | 26/10/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| 2 | **Phân quyền** <br> - viewer/editor; viewer sửa → 403 READ_ONLY. <br> - Chỉ chủ được chia sẻ và xoá. | 27/10/2026 | 27/10/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html |
| 3 | **UI chia sẻ** <br> - Panel chia sẻ, đổi quyền, thu hồi. <br> - Badge "chỉ xem"/"sửa được", editor read-only cho viewer. | 28/10/2026 | 28/10/2026 | https://nextjs.org/docs/app/building-your-application/deploying/static-exports |
| 4 | **Thu hồi & dọn dẹp** <br> - Unshare xoá cả 2 item. <br> - Xoá note dọn member và index chia sẻ. | 29/10/2026 | 29/10/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 5 | **Kiểm thử** <br> - Kịch bản hai tài khoản thử nghiệm, 17 bước. <br> - Viewer gọi thẳng API vẫn bị 403. | 30/10/2026 | 30/10/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html |

### Kết quả đạt được:

- Chia sẻ theo từng note, thu hồi tức thì.
- Viewer không sửa được dù dùng Postman.
- Xoá note không để lại quyền rác.

---

👉 **Kết luận:** Chia sẻ và phân quyền hoàn chỉnh: cộng tác có kiểm soát, quyền kiểm ở server.
