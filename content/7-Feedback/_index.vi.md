---
title: "Chia sẻ và đóng góp ý kiến"
date: 2026-11-11
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

# Chia sẻ và đóng góp ý kiến

### Cảm nhận về chương trình thực tập FCAJ

Điều em thấy có giá trị nhất là chương trình buộc mình **sở hữu toàn bộ vòng
đời** của một sản phẩm: từ bảo vệ tài khoản, chọn region, viết hạ tầng bằng code,
đến xử lý lỗi 403 ở CloudFront, đọc hoá đơn và dọn tài nguyên. Trước kỳ thực tập,
em biết viết một hàm Lambda; sau kỳ thực tập, em biết một hệ thống nhiều người
dùng cần những gì để chạy được và không mất dữ liệu.

Ba bài học em nhớ nhất:

1. **Đọc lỗi trước khi sửa code.** Lỗi `AccessDenied` tưởng là mất quyền IAM hoá ra
   là SCP của account Free plan giới hạn region. Hiểu đúng tầng nào đang chặn giúp
   tiết kiệm hàng giờ.
2. **Chi phí là một phần của thiết kế.** Một dịch vụ "chỉ 9 USD/tháng" (WAF) có
   thể lớn hơn toàn bộ phần còn lại; quyết định bật nó là quyết định kỹ thuật, không
   chỉ là quyết định bảo mật.
3. **Hạ tầng phải dựng lại được.** Chuyển CloudFront/WAF sang CloudFormation giúp
   em thấy giá trị thật của "infrastructure as code": xoá đi rồi dựng lại được,
   không phải nhớ lệnh.

Mentor và team admin phản hồi nhanh, đặc biệt khi em bị chặn bởi chính sách tài
khoản hoặc cần giải thích một lỗi AWS khó. Các buổi chia sẻ/event cũng mở rộng
góc nhìn: từ TCBS đến bảo mật chuỗi lỗ hổng, từ Nitro đến MCP.

### Mức độ hài lòng

| Tiêu chí | Điểm (1–5) | Ghi chú |
|---|---|---|
| Nội dung và lộ trình chương trình | 5 | Có mốc rõ ràng, đi từ cơ bản đến sản phẩm thật |
| Hỗ trợ từ mentor / team admin | 5 | Phản hồi nhanh, gỡ chặn kịp thời |
| Môi trường và văn hóa | 5 | Cởi mở, khuyến khích hỏi |
| Cơ hội thực hành | 4 | Nhiều dịch vụ bị chính sách tài khoản chặn, phải tìm đường vòng |
| Tài liệu và hướng dẫn | 4 | Tốt, nhưng một số chỗ còn phải tự đọc AWS Docs |
| Thời lượng và lịch | 3 | Khá gấp ở giai đoạn cuối |
| Hỗ trợ hành chính | 4 | Ổn, có thể rõ hơn về quy trình nộp |

**Trung bình: 4,3/5.**

### Những điểm cần cải thiện

- **Lịch trình:** giai đoạn cuối dồn nhiều việc (báo cáo, blog, demo). Nên chốt
  phạm vi sớm hơn và có mốc trung gian cho phần báo cáo.
- **Chính sách tài khoản:** account Free plan/SCP chặn một số dịch vụ và region.
  Nên có checklist "dịch vụ nào bị chặn" hoặc một account sandbox riêng cho học
  viên.
- **Hướng dẫn chi phí sớm hơn:** WAF, log, CloudFront là những khoản dễ gây bất
  ngờ; một buổi ngắn về đọc hoá đơn và Budgets ngay từ tuần đầu sẽ hữu ích.
- **Review kỹ thuật định kỳ:** thêm 1–2 buổi review code/kiến trúc giữa kỳ để phát
  hiện sớm lỗi thiết kế (ví dụ: chọn sai khoá DynamoDB).
- **Tiêu chí chấm rõ hơn:** rubric cho blog và báo cáo nên nêu ví dụ cụ thể để
  người học biết cần đạt gì.
- **Nhiều dự án nhóm hơn:** làm một phần theo nhóm sẽ sát môi trường làm việc thật
  hơn, đặc biệt về phối hợp và review chéo.

### Có giới thiệu chương trình cho bạn bè không? Vì sao?

**Có.** Em sẽ giới thiệu, với ba lý do:

1. **Được làm thật, không chỉ xem tutorial.** Người học tự dựng tài khoản, tự
   deploy, tự gỡ lỗi và tự chịu trách nhiệm chi phí — đúng thứ nhà tuyển dụng hỏi.
2. **Có người gỡ chặn.** Mentor phản hồi nhanh khi gặp lỗi chính sách hoặc lỗi
   AWS khó, thay vì để học viên mắc kẹt vài ngày.
3. **Có sản phẩm để khoe.** Sau kỳ thực tập, mỗi người có một sản phẩm chạy thật
   kèm báo cáo, blog và hạ tầng là code — hữu ích cho CV.

Điều em sẽ nói rõ với bạn trước khi giới thiệu: chương trình cần **tự học cao**,
không phải khóa "cầm tay chỉ việc"; khối lượng khoảng 10–15 giờ/tuần và có những
tuần phải chờ CloudFront hoặc gỡ lỗi chính sách tài khoản. Ai thích tự làm và
muốn có sản phẩm thật thì rất phù hợp.
