---
title: "Bản đề xuất"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# NoteCollab
## Ứng dụng ghi chú cộng tác serverless trên AWS

### 1. Tổng quan bài toán / giải pháp

NoteCollab là ứng dụng web ghi chú cho nhóm nhỏ (5–50 người), chạy hoàn toàn trên
dịch vụ serverless của AWS. Người dùng đăng nhập bằng tài khoản riêng, tạo ghi
chú có định dạng, chia sẻ cho thành viên khác với vai trò *người xem* hoặc *người
sửa*, đính kèm ảnh, xem lại lịch sử phiên bản và chia sẻ theo nhóm.

**Bài toán.** Nhóm nhỏ cần một nơi ghi chú chung, nhưng ba việc sau thường bị làm
ẩu: (1) hai người sửa cùng lúc thì người lưu sau ghi đè người trước; (2) chia sẻ
theo cả tài liệu thay vì từng ghi chú, khó thu hồi quyền; (3) dữ liệu nằm ở dịch
vụ bên thứ ba, tổ chức không kiểm soát được vòng đời của nó.

**Giải pháp.** Một prototype chạy được, giải quyết đúng ba việc trên ở tầng server:

- **Chống ghi đè**: mỗi ghi chú có `version`; khi lưu, client gửi
  `expectedVersion`, DynamoDB kiểm bằng `ConditionExpression`. Lệch version →
  **409 Conflict** kèm bản mới nhất để người dùng quyết định.
- **Phân quyền theo từng ghi chú**: `viewer`/`editor` cho từng người, và vai trò
  theo nhóm. Quyền được kiểm **trong Lambda** ở mọi thao tác, không chỉ ẩn nút.
- **Dữ liệu thuộc tổ chức**: toàn bộ nằm trong DynamoDB và S3 của chính AWS
  account triển khai. Hạ tầng là code: backend bằng SAM, phần edge
  (CloudFront + WAF + function + OAC + key group) bằng CloudFormation, nên dựng
  lại được bằng hai lệnh.

Ngoài ba điểm trên, bản hiện tại còn có: lịch sử 30 phiên bản + khôi phục, ảnh
đính kèm (tối đa 2 MB), nhóm chia sẻ, và presence dạng polling 10 giây (biết ai
đang mở ghi chú — không phải realtime).

### 2. Mục tiêu & phạm vi

#### Mục tiêu

| Loại | Mục tiêu |
|---|---|
| Chức năng | CRUD ghi chú; autosave; chống ghi đè; chia sẻ viewer/editor; nhóm; ảnh; lịch sử phiên bản |
| Kỹ thuật | Serverless thuần (không server chạy 24/7); hạ tầng là code; mọi thao tác ghi đều kiểm quyền ở server |
| Vận hành | Giám sát bằng CloudWatch (5 alarm); log retention 7 ngày; có budget và WAF |
| Học tập | Đi hết vòng đời: thiết kế → triển khai → kiểm thử → vận hành → kiểm soát chi phí |

#### Trong phạm vi

- Web app cho desktop/mobile browser; một region `ap-southeast-1`.
- Đăng nhập Cognito (Hosted UI, authorization code + PKCE).
- Chia sẻ theo email và theo nhóm; hai vai trò viewer/editor.
- Ảnh đính kèm lưu S3 private, hiển thị qua CloudFront.

#### Ngoài phạm vi (đã cân nhắc, không làm)

- Realtime bằng WebSocket/CRDT — presence chỉ là polling; autosave + 409 đủ an
  toàn dữ liệu.
- Ứng dụng mobile native, thông báo email/push.
- Đa tổ chức (multi-tenant), SSO doanh nghiệp, phân quyền theo phòng ban.
- Chỉnh sửa offline, đồng bộ hai chiều.

#### Chỉ số thành công

| Chỉ số | Mục tiêu |
|---|---|
| Độ trễ API (p95) | < 300 ms |
| Tỉ lệ lỗi 5xx | < 1% |
| Chi phí hạ tầng/tháng | < 15 USD (đã gồm WAF ~9 USD) |
| Rò rỉ dữ liệu giữa hai người dùng | 0 |
| Thời gian dựng lại toàn bộ từ template | < 15 phút |

### 3. Vấn đề cần giải quyết

#### 3.1 Hai người sửa cùng một ghi chú

Cách dễ là "ai lưu sau thì thắng". Với ghi chú, cách đó mất dữ liệu âm thầm.
NoteCollab dùng **optimistic concurrency**: mỗi lần lưu kèm `expectedVersion`,
DynamoDB từ chối nếu version đã đổi. Client nhận 409, hiện bản mới nhất và để
người dùng chọn giữ bản của mình hay lấy bản kia.

#### 3.2 Chia sẻ và thu hồi quyền

Chia sẻ theo cả tài liệu thì không thu hồi được từng phần. NoteCollab gắn quyền
vào **từng ghi chú** (theo email) và **từng nhóm**; quyền được kiểm ở server nên
gọi thẳng API cũng không vượt được. Nhóm dùng quyền động: thêm người vào nhóm là
người đó thấy ghi chú ngay, không phải cấp lại quyền cho từng ghi chú.

#### 3.3 Dữ liệu thuộc về tổ chức

Với nhóm có quy định dữ liệu phải nằm trong AWS account của mình, dùng SaaS bên
ngoài là không được phép. NoteCollab giữ toàn bộ dữ liệu trong account triển
khai: DynamoDB và S3 ở `ap-southeast-1`, không có dịch vụ lưu trữ của bên thứ ba.
Tổ chức tự backup, tự xoá, tự export. (CloudFront có cache nội dung tĩnh/ảnh ở
edge trong thời gian ngắn — đây là cache, không phải nơi lưu dữ liệu.)

#### 3.4 Ảnh trong ghi chú

Nhúng base64 vào nội dung sẽ phình item DynamoDB (giới hạn 400 KB). NoteCollab
đẩy ảnh sang S3 private: trình duyệt xin presigned URL để upload, xem qua
CloudFront với signed cookie. Không có cookie thì 403.

#### Các bên liên quan

| Bên | Mối quan tâm |
|---|---|
| Thành viên nhóm | Soạn nhanh, không mất dữ liệu |
| Trưởng nhóm | Biết ai được xem/sửa gì |
| Quản trị viên | Hạ tầng đơn giản, có cảnh báo, không có server để vá |
| Tổ chức | Dữ liệu nằm trong account của mình |

### 4. Kiến trúc giải pháp sơ bộ

![Kiến trúc NoteCollab](/images/2-Proposal/notecollab-architecture.png)

> Sơ đồ vẽ bằng draw.io với bộ icon chính thức của AWS, lưu tại
> `static/images/2-Proposal/notecollab-architecture.png`.

#### Dịch vụ sử dụng

| Dịch vụ | Vai trò | Lý do chọn |
|---|---|---|
| **CloudFront** | CDN + HTTPS; 3 behavior: tĩnh, `/api/*`, `/img/*` | Cache edge, TLS miễn phí, OAC, gắn WAF |
| **AWS WAF** | Chặn bot/scan/brute-force ở edge | Managed rules + rate-limit theo IP |
| **Amazon S3** | Frontend tĩnh (`out/`) và ảnh đính kèm | Rẻ, bền, bucket private + OAC |
| **Amazon Cognito** | Đăng ký/đăng nhập, phát JWT | Không phải tự viết auth |
| **API Gateway (HTTP API)** | Cửa vào API, JWT authorizer, throttle | Rẻ hơn REST API, authorizer tích hợp |
| **AWS Lambda** | Xử lý nghiệp vụ (một router) | Scale-to-zero |
| **Amazon DynamoDB** | Notes, thành viên, nhóm, phiên bản, presence | On-demand, single-table, TTL |
| **CloudWatch** | Logs, metrics, 5 alarm | Tích hợp sẵn |
| **AWS Budgets** | Cảnh báo chi phí | Chốt chặn ngân sách |
| **AWS SAM** | Hạ tầng dưới dạng code | `sam deploy` dựng lại toàn bộ |

Region: **`ap-southeast-1`** (Singapore). CloudFront là dịch vụ global nên không
thuộc region nào.

#### Thiết kế dữ liệu (một bảng)

| Item | PK | SK |
|---|---|---|
| Ghi chú (kèm nội dung HTML) | `NOTE#<id>` | `META` |
| Thành viên trực tiếp | `NOTE#<id>` | `MEMBER#<email>` |
| Index "chia sẻ cho tôi" | `USER#<email>` | `SHARE#<id>` |
| Phiên bản | `NOTE#<id>` | `VER#<6 chữ số>` |
| Presence (có TTL) | `NOTE#<id>` | `PRESENCE#<email>` |
| Nhóm / thành viên / note của nhóm | `GROUP#<gid>` | `META` / `MEMBER#` / `NOTE#` |
| Index "nhóm của tôi" | `USER#<email>` | `GROUP#<gid>` |

GSI1 (`OWNER#<sub>` + `updatedAt#<id>`) dùng để lấy danh sách ghi chú của mình mà
không scan.

#### Luồng chính

1. Mở trang → CloudFront trả `index.html` từ S3 (OAC).
2. Đăng nhập → Cognito Hosted UI → callback kèm `code` → đổi lấy `id_token` (PKCE).
3. Mọi thao tác ghi chú gọi `https://<cloudfront>/api/...` kèm Bearer token;
   CloudFront thêm header `X-Origin-Verify` khi gọi API Gateway.
4. API Gateway kiểm JWT (sai/thiếu → 401, không vào Lambda); Lambda kiểm quyền
   trên từng ghi chú rồi đọc/ghi DynamoDB.
5. Ảnh: xin presigned URL → upload thẳng S3; xem qua `/img/...` với signed cookie.
6. Lambda ghi log/metrics; alarm báo lỗi 5xx, lỗi hàm, latency, throttle.

#### Bảo mật

- S3 **chặn toàn bộ public access**; chỉ CloudFront đọc qua OAC + `AWS:SourceArn`.
- JWT xác thực tại API Gateway; `ownerId` lấy từ claim `sub`, không tin client.
- Quyền ghi chú kiểm trong Lambda (chủ → thành viên → nhóm).
- Ảnh: bucket private, signed cookie (key group), trần 2 MB, allowlist content-type.
- **WAF**: 3 managed rule group + rate-limit 300 request/5 phút/IP; rule
  `SizeRestrictions_BODY` hạ về Count để không chặn lưu ghi chú lớn.
- Gọi thẳng `execute-api` bị chặn bởi header `X-Origin-Verify` (shared secret
  giữa CloudFront và backend).
- Giới hạn nội dung: title ≤ 200 ký tự, content ≤ 100 KB; API Gateway throttle
  10 req/s.

#### Khả năng mở rộng

Lambda và DynamoDB on-demand tự scale; CloudFront hấp thụ tải đọc. Nút thắt đầu
tiên là concurrency mặc định của account (1.000) và chi phí log — cả hai còn xa
với quy mô nhóm nhỏ.

### 5. Kế hoạch & Timeline thực hiện

| Tuần | Mốc | Sản phẩm bàn giao |
|---|---|---|
| 1 | M0 | Tài khoản an toàn, CLI, `GET /hello` trên cloud |
| 2 | M1 | DynamoDB + Lambda + HTTP API, CRUD ghi chú |
| 3 | M2 | Frontend tĩnh trên CloudFront gọi được API |
| 4 | M3 | Cognito + JWT authorizer, cách ly người dùng |
| 5–6 | M4 | Editor, autosave, xử lý 409 |
| 7 | M5 | Chia sẻ viewer/editor, kiểm quyền trong Lambda |
| 8 | M6a | Presence polling, lịch sử phiên bản + khôi phục |
| 9–10 | M8 | Ảnh đính kèm, nhóm chia sẻ |
| 11 | M7 | CloudWatch alarm, log retention, rate limit, budget |
| 12 | — | WAF, signed cookie, hoàn thiện báo cáo, demo |

Phụ thuộc: M2 cần M1; M3 cần M2; M4 cần M3. M6a và M8 có thể đổi thứ tự. Dự
phòng 1 tuần cho rủi ro phát sinh; nếu trượt, cắt M6a trước.

### 6. Bảng dự toán ngân sách & chi phí

Giả định: 50 người dùng hoạt động, 10.000 request API/tháng, 200 MB dữ liệu ghi
chú, 2 GB truyền ra qua CloudFront.

| Dịch vụ | Cách tính | Chi phí/tháng |
|---|---|---|
| **AWS WAF** | 1 web ACL (5 USD) + 4 rule (4 USD) | **9,00 USD** |
| API Gateway | 10.000 request | 0,01 USD |
| Lambda | 10.000 request, 256 MB | ~0,00 USD (free tier) |
| DynamoDB | on-demand, < 1 GB | ~0,00–0,01 USD |
| S3 (frontend + ảnh) | 0,3 GB + request | ~0,01 USD |
| CloudFront | 2 GB ra, < 10M request | 0,00 USD (free tier) |
| CloudWatch Logs | ~100 MB, retention 7 ngày | 0,00–0,05 USD |
| CloudWatch Alarms | 5 alarm | 0,00 USD (10 alarm đầu miễn phí) |
| Cognito | < 10.000 MAU | 0,00 USD |
| AWS Budgets | 1 budget | 0,00 USD |
| **Tổng** | | **≈ 9,05–9,15 USD** |

Ghi chú:

- **WAF là khoản cố định lớn nhất** và chiếm gần như toàn bộ hoá đơn — đúng với
  nhận xét "ở quy mô nhỏ, chi phí cố định chiếm ưu thế".
- Budget đặt **15 USD** để có khoảng an toàn; vượt ngưỡng có thể kích hoạt
  guardrail ngân sách (SCP) và ảnh hưởng Lambda.
- Từ 01/02/2027 WAF chuyển sang tính theo resource (~7,30 USD/tháng) + request,
  tổng sẽ giảm nhẹ.

**Chi phí phát triển:** hạ tầng giai đoạn phát triển nằm trong free tier (gần 0
USD); công cụ (VS Code, draw.io, Git) 0 USD; tên miền riêng (tuỳ chọn) ~12
USD/năm.

**Tối ưu:** chỉ dùng dịch vụ trả theo request; log retention 7 ngày; không dùng
NAT Gateway/RDS/ECS; xoá tài nguyên không dùng sau mỗi lần thử.

### 7. Rủi ro & phương án giảm thiểu

| Rủi ro | Khả năng | Tác động | Giảm thiểu |
|---|---|---|---|
| Vượt ngân sách do bật dịch vụ đắt (NAT, RDS) | Thấp | Cao | Budget + kiểm hoá đơn; danh sách đen dịch vụ đắt |
| Guardrail ngân sách chặn Lambda khi chạm ngưỡng | Trung bình | Cao | Budget 15 USD; theo dõi forecast trước demo |
| WAF chặn nhầm (body lớn, false positive) | Trung bình | Cao | Override `SizeRestrictions_BODY` → Count; test lưu note > 8 KB sau mỗi lần đổi rule |
| CloudFront/WAF cấu hình sai → site 403 | Trung bình | Cao | Checklist trước demo; kiểm tra header `X-Cache`, `x-amzn-*` |
| Xung đột dữ liệu không được phát hiện | Thấp | Trung bình | `ConditionExpression` ở DynamoDB, không kiểm ở app |
| Cognito sai callback/PKCE | Trung bình | Trung bình | Khai báo chính xác cả URL có/không `/` |
| Lộ dữ liệu giữa hai người dùng do lỗi logic | Thấp | Cao | Test 2 tài khoản trước mỗi release; mọi truy vấn scope theo chủ/quyền |
| Trễ tiến độ do học công cụ mới | Trung bình | Trung bình | Mốc có tiêu chí rõ; cắt M6a nếu trượt |

**Dự phòng:** dựng lại stack bằng `sam deploy` từ template; nếu chi phí tăng bất
thường thì xoá stack (dữ liệu demo tạo lại được); nếu hết thời gian, ưu tiên
M0–M5 (đủ demo sản phẩm hoàn chỉnh).
