---
title: "Tuần 1"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

# Tuần 1: Làm quen & an toàn tài khoản

### Mục tiêu tuần 1:

- Làm quen thành viên chương trình, nắm quy định và mục tiêu 11 tuần.
- Ôn khái niệm cloud, AWS global infrastructure (Region, AZ, Edge).
- Bảo vệ tài khoản: MFA, user admin, budget cảnh báo.
- Cài toolchain: AWS CLI v2, SAM CLI, Node 22, Docker.
- Deploy hàm hello-world đầu tiên lên AWS.

### Công việc trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Kickoff & phạm vi** <br> - Đọc quy định thực tập, thống nhất mục tiêu và sản phẩm bàn giao. <br> - Tạo repo, ghi chú kế hoạch 11 tuần. | 14/09/2026 | 14/09/2026 | https://aws.amazon.com/what-is-cloud-computing/ |
| 2 | **Cloud & AWS cơ bản** <br> - Region/AZ/Edge, mô hình trả theo mức dùng. <br> - Tìm hiểu chính sách Free plan và SCP của tài khoản. | 15/09/2026 | 15/09/2026 | https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html |
| 3 | **An toàn tài khoản** <br> - Bật MFA cho root, tạo user admin, tạo access key. <br> - Bật AWS Budgets cảnh báo 5 và 20 USD. | 16/09/2026 | 16/09/2026 | https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html |
| 4 | **Toolchain** <br> - Cài AWS CLI v2, SAM CLI, Node 22, Docker. <br> - Kiểm tra danh tính và region bằng sts get-caller-identity. | 17/09/2026 | 17/09/2026 | https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/ |
| 5 | **Hello-world** <br> - Tạo SAM template tối giản, sam build/deploy. <br> - Gọi GET /hello, ghi chú lỗi SCP chặn region. | 18/09/2026 | 18/09/2026 | https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/ |

### Kết quả đạt được:

- Tài khoản có MFA, user admin riêng, budget cảnh báo.
- Toolchain chạy được trên máy Windows (AWS CLI, SAM, Node, Docker).
- Hàm hello-world deploy thành công, hiểu vì sao bị chặn region.

---

👉 **Kết luận:** Môi trường phát triển đã sẵn sàng và tài khoản được bảo vệ.
