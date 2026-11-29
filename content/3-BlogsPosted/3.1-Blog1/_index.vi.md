---
title: "Blog 1 - Đọc AccessDenied đúng cách: 4 tầng chặn quyền và account Free plan"
date: 2026-11-26
weight: 1
chapter: false
---

# Blog 1: Đọc AccessDenied đúng cách: 4 tầng chặn quyền và account Free plan

### Bài đăng

- **Cộng đồng:** AWS Study Group VN (Facebook)
- [**Link:**](https://www.facebook.com/groups/awsstudygroupfcj/posts/2350194485745510)

### Nội dung chính

- `AdministratorAccess` vẫn có thể bị chặn: SCP nằm trên IAM và deny ở đây thắng tất cả.
- Cách phân biệt lỗi SCP với lỗi IAM chỉ bằng một câu trong message: `with an explicit deny in a service control policy`.
- Account mới từ 15/07/2025 dùng Free plan: 100 USD credit (+100 USD hoạt động), tối đa 6 tháng, giới hạn dịch vụ.
- Free plan đặt account vào organization do AWS quản lý và gắn SCP giới hạn region; với Việt Nam, region "nhà" là Sydney.
- Cách chẩn đoán 5 bước và 3 cách xử lý (làm trong region cho phép, nâng Paid plan, nhờ management account gỡ).
- Bẫy khác: AWS Budgets cũng tự gắn SCP theo action và có thể chặn `lambda:InvokeFunction`.

### Điều học được

- Gặp AccessDenied thì đọc message trước, đừng đổi access key.
- Quyền thật là giao của IAM, boundary, SCP và resource policy.
- Hiểu Free plan giúp chọn region và ngân sách ngay từ đầu.
