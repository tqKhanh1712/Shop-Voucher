# 02. Yêu cầu Hệ thống (Functional & Non-Functional Requirements)

> **Ghi chú đối chiếu**: Các yêu cầu chức năng (`FR`) dưới đây được tổng hợp và nhóm theo phân hệ từ các màn hình thực tế trong `apps/web/app/[locale]/` và các endpoint trong `apps/api/src/*/*.controller.ts`. Mức ưu tiên sử dụng chuẩn **MoSCoW** (`Must`, `Should`, `Could`, `Won't`).

---

## 1. Yêu cầu Chức năng (Functional Requirements)

### 1.1. Phân hệ Tài khoản & Xác thực (Auth & Users)

| Mã FR | Mô tả yêu cầu | Vai trò | Màn hình (`apps/web`) | API (`apps/api`) | MoSCoW |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-01** | Đăng ký tài khoản mới (Customer hoặc Partner kèm thông tin doanh nghiệp) và gửi mã xác thực tài khoản. | Guest | `/register` | `POST /auth/register`, `POST /auth/request-account-verification` | Must |
| **FR-02** | Xác thực tài khoản bằng mã xác minh để kích hoạt trạng thái `ACTIVE`. | Guest | `/register` | `POST /auth/verify-account` | Must |
| **FR-03** | Đăng nhập, làm mới phiên đăng nhập (refresh session) và đăng xuất (thu hồi phiên). | All Users | `/login` | `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout` | Must |
| **FR-04** | Quên mật khẩu và đặt lại mật khẩu qua liên kết/token gửi về email. | Guest | `/forgot-password`, `/reset-password` | `POST /auth/forgot-password`, `POST /auth/reset-password` | Must |
| **FR-05** | Xem và cập nhật thông tin hồ sơ cá nhân hoặc xóa/vô hiệu hóa hồ sơ theo quyền. | All Users | `/profile` | `PATCH /users/profile`, `DELETE /users/profile` | Should |
| **FR-06** | Quản trị danh sách người dùng: khóa/mở khóa tài khoản (`status`) và thay đổi vai trò (`role`). | Admin | `/admin/users` | `GET /users/admin/list`, `PATCH /users/admin/:id/status`, `PATCH /users/admin/:id/role` | Must |

### 1.2. Phân hệ Danh mục & Tìm kiếm (Catalog & Search)

| Mã FR | Mô tả yêu cầu | Vai trò | Màn hình (`apps/web`) | API (`apps/api`) | MoSCoW |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-07** | Xem danh sách voucher công khai đang mở bán, lọc theo danh mục, tỉnh/thành phố, đối tác và xem chi tiết chiến dịch. | Guest, Customer | `/`, `/voucher/[id]`, `/for-customers` | `GET /vouchers`, `GET /vouchers/:id`, `GET /vouchers/categories`, `GET /vouchers/provinces`, `GET /vouchers/partners` | Must |
| **FR-08** | Tìm kiếm voucher thông minh (kết hợp từ khóa, mở rộng từ đồng nghĩa `SearchSynonym` và tìm kiếm ngữ nghĩa) và ghi nhận lượt tìm kiếm/click (`SearchLog`). | Guest, Customer | `/` | `GET /vouchers/search`, `POST /vouchers/search/click` | Should |
| **FR-09** | Quản lý danh mục voucher phân cấp (tạo, sửa, xóa, sắp xếp thứ tự hiển thị). | Admin | `/admin/categories` | `GET/POST /vouchers/admin/categories`, `PATCH/DELETE /vouchers/admin/categories/:id`, `GET /vouchers/admin/categories/options` | Should |

### 1.3. Phân hệ Giỏ hàng, Đơn hàng & Giữ chỗ (Cart & Orders)

| Mã FR | Mô tả yêu cầu | Vai trò | Màn hình (`apps/web`) | API (`apps/api`) | MoSCoW |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-10** | Quản lý giỏ hàng: thêm chiến dịch voucher, cập nhật số lượng, xóa item khỏi giỏ (`CartItem`). | Customer | `/cart`, `/voucher/[id]` | `GET /cart`, `POST /cart/items`, `PATCH /cart/items/:id`, `DELETE /cart/items/:id` | Must |
| **FR-11** | Tạo đơn hàng từ giỏ hàng hoặc mua ngay, đồng thời giữ chỗ tồn kho có thời hạn (`InventoryReservation`), lưu snapshot chính sách hoàn tiền trên `OrderItem` và hỗ trợ tùy chọn mua tặng (`isGift`, `recipientEmail`, `recipientNote`). | Customer | `/checkout` | `POST /orders` | Must |
| **FR-12** | Xem danh sách và chi tiết lịch sử đơn hàng của cá nhân hoặc toàn hệ thống (Admin). | Customer, Admin | `/customer/orders`, `/admin/orders` | `GET /orders`, `GET /orders/:id`, `GET /orders/admin/list` | Must |
| **FR-13** | Yêu cầu hoàn tiền cho đơn hàng đủ điều kiện theo chính sách đã lưu vết tại thời điểm mua (Customer tự yêu cầu hoặc Admin xử lý hoàn tiền). | Customer, Admin | `/customer/orders`, `/admin/orders` | `POST /orders/:id/refund`, `POST /orders/admin/:id/refund` | Should |

### 1.4. Phân hệ Thanh toán đa cổng (Payments)

| Mã FR | Mô tả yêu cầu | Vai trò | Màn hình (`apps/web`) | API (`apps/api`) | MoSCoW |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-14** | Khởi tạo giao dịch thanh toán cho đơn hàng qua một trong 4 cổng: **Stripe, PayPal, ZaloPay, MoMo** (có cơ chế `idempotencyKey` và giới hạn 1 attempt đang hoạt động/đơn). | Customer | `/checkout` | `POST /payments/:orderId` | Must |
| **FR-15** | Theo dõi trạng thái thanh toán (polling/trang return sau khi chuyển hướng từ cổng thanh toán) và hỗ trợ hoàn tất thanh toán mô phỏng trong môi trường kiểm thử. | Customer | `/payments/return/[provider]` | `GET /payments/:paymentId/status`, `POST /payments/:paymentId/mock-success` | Must |
| **FR-16** | Tiếp nhận và xác thực kết quả thanh toán bất đồng bộ từ cổng thanh toán (Webhook/IPN/Capture), đảm bảo đối soát số tiền/tiền tệ, cập nhật đơn hàng thành `PAID`/`CONFIRMED` và kích hoạt phát hành mã voucher. | Payment Gateways | — | `POST /payments/stripe/webhook`, `POST /payments/zalopay/callback`, `POST /payments/momo/ipn`, `POST /payments/paypal/capture`, `POST /payments/paypal/webhook` | Must |

### 1.5. Phân hệ Chiến dịch, Ví Voucher & Đổi mã (Vouchers & Redemption)

| Mã FR | Mô tả yêu cầu | Vai trò | Màn hình (`apps/web`) | API (`apps/api`) | MoSCoW |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-17** | Tạo mới, chỉnh sửa, tạm dừng/kích hoạt và gửi duyệt chiến dịch voucher (`VoucherCampaign`), gắn chi nhánh áp dụng (`CampaignBranch`) và chính sách hoàn/hủy. | Partner | `/partner/vouchers`, `/partner/vouchers/new`, `/partner/vouchers/[id]`, `/partner/vouchers/[id]/edit` | `POST /vouchers`, `PATCH /vouchers/:id`, `POST /vouchers/:id/submit`, `PATCH /vouchers/partner/:id/status`, `GET /vouchers/partner/list`, `GET /vouchers/partner/:id` | Must |
| **FR-18** | Phê duyệt hoặc từ chối chiến dịch voucher đang chờ duyệt (`PENDING_APPROVAL`), quản lý trạng thái chiến dịch toàn sàn. | Admin | `/admin/vouchers` | `GET /vouchers/admin/pending`, `GET /vouchers/admin/list`, `PATCH /vouchers/admin/:id/approve`, `PATCH /vouchers/admin/:id/reject`, `PATCH /vouchers/admin/:id/status` | Must |
| **FR-19** | Xem ví voucher cá nhân (danh sách mã `VoucherCode`, trạng thái, hạn dùng, mã QR) và đối tác theo dõi danh sách mã đã phát hành của chiến dịch. | Customer, Partner | `/customer/vouchers`, `/partner/vouchers/[id]` | `GET /vouchers/customer/wallet`, `GET /vouchers/partner/:id/codes` | Must |
| **FR-20** | Xác minh thông tin mã voucher (`verify`) và thực hiện đổi mã (`redeem`) tại chi nhánh áp dụng (quét QR hoặc nhập mã), ghi nhận lịch sử `VoucherUsageLog`. | Partner, Partner Staff | `/partner/redeem` | `GET /vouchers/redeem/verify/:code`, `POST /vouchers/redeem` | Must |
| **FR-21** | Khóa hoặc mở khóa mã voucher cụ thể trong trường hợp cần xử lý sự cố/gian lận. | Partner, Admin | `/partner/vouchers/[id]`, `/admin/vouchers` | `PATCH /vouchers/codes/:codeId/lock`, `PATCH /vouchers/codes/:codeId/unlock` | Could |

### 1.6. Phân hệ Đối tác, Chi nhánh & Nhân viên (Partners)

| Mã FR | Mô tả yêu cầu | Vai trò | Màn hình (`apps/web`) | API (`apps/api`) | MoSCoW |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-22** | Quản lý hồ sơ đối tác và xem dashboard tổng quan hiệu suất kinh doanh của đối tác. | Partner | `/partner`, `/partner/profile`, `/for-partners` | `GET /partners/profile`, `PATCH /partners/profile`, `GET /partners/dashboard` | Should |
| **FR-23** | Quản lý danh sách chi nhánh (`Branch`) theo tỉnh/thành phố và quản lý tài khoản nhân viên chi nhánh (`PARTNER_STAFF`). | Partner | `/partner/branches`, `/partner/staff` | `GET/POST /partners/branches`, `PATCH/DELETE /partners/branches/:id`, `GET/POST /partners/staff`, `PATCH/DELETE /partners/staff/:id`, `GET /partners/provinces` | Must |
| **FR-24** | Phê duyệt, từ chối, khóa/mở khóa đối tác và theo dõi dashboard hiệu suất toàn hệ thống. | Admin | `/admin`, `/admin/partners` | `GET /partners/admin/list`, `PATCH /partners/admin/:id/approve`, `PATCH /partners/admin/:id/reject`, `PATCH /partners/admin/:id/toggle-status`, `GET /partners/admin/dashboard`, `GET /partners/admin/dashboard/performance`, `GET /partners/admin/:id/branches` | Must |

### 1.7. Phân hệ Đánh giá & Khiếu nại (Reviews & Complaints)

| Mã FR | Mô tả yêu cầu | Vai trò | Màn hình (`apps/web`) | API (`apps/api`) | MoSCoW |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-25** | Gửi đánh giá (số sao, bình luận) cho chiến dịch voucher và xem danh sách đánh giá công khai. | Customer, Guest | `/voucher/[id]` | `POST /reviews`, `GET /reviews/campaign/:campaignId` | Could |
| **FR-26** | Tạo khiếu nại liên quan đến đơn hàng/voucher/thanh toán/đối tác, trao đổi tin nhắn đa bên (`ComplaintMessage`), đóng/mở lại khiếu nại; Partner phản hồi và Admin điều phối/xử lý. | Customer, Partner, Admin | `/customer/complaints`, `/partner/complaints`, `/admin/complaints` | `POST/GET /complaints`, `POST /complaints/:id/messages`, `PATCH /complaints/:id/close`, `PATCH /complaints/:id/reopen`, `GET /complaints/partner/list`, `POST /complaints/partner/:id/messages`, `GET /complaints/admin/list`, `PATCH /complaints/admin/:id/manage`, `PATCH /complaints/admin/:id/reply` | Should |

### 1.8. Phân hệ Quản trị Nội dung & Nhật ký (CMS & Audit)

| Mã FR | Mô tả yêu cầu | Vai trò | Màn hình (`apps/web`) | API (`apps/api`) | MoSCoW |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-27** | Quản lý nội dung hiển thị (Banner, Bài viết, Popup, Chính sách) và hiển thị nội dung đã xuất bản ra trang công khai. | Admin, Guest | `/admin/content`, `/` | `GET /content`, `GET /content/slug/:slug`, `GET /content/admin/list`, `POST /content/admin`, `PATCH /content/admin/:contentId` | Could |
| **FR-28** | Ghi nhận và tra cứu nhật ký tác động của quản trị viên (`AuditLog`) và nhật ký hoạt động người dùng/hệ thống (`ActivityLog`). | Admin | `/admin/audit-logs` | `GET /admin/audit-logs`, `GET /admin/audit-logs/:activityId`, `POST /auth/activity` | Should |

---

## 2. Yêu cầu Phi chức năng (Non-Functional Requirements)

> Các yêu cầu phi chức năng được viết dưới dạng **tiêu chuẩn chất lượng nghiệp vụ**; cơ chế kỹ thuật đang áp dụng trong mã nguồn được đặt riêng ở cột tham chiếu.

| Mã NFR | Nhóm | Yêu cầu Phi chức năng (Chuẩn BA) | Cơ chế kỹ thuật tham chiếu (trong code) |
| :--- | :--- | :--- | :--- |
| **NFR-01** | **Bảo mật xác thực** | Mật khẩu người dùng, token đặt lại mật khẩu, mã xác thực tài khoản và refresh token tuyệt đối không được lưu dưới dạng văn bản gốc (plaintext). | Mã hóa băm 1 chiều (`bcrypt` cho mật khẩu; hash SHA-256 `Char(64)` cho token/code và `AuthSession`). |
| **NFR-02** | **Kiểm soát truy cập** | Mọi thao tác nghiệp vụ phải được kiểm tra đúng vai trò (`CUSTOMER`, `PARTNER`, `PARTNER_STAFF`, `ADMIN`) và phạm vi sở hữu dữ liệu (đối tác không được thao tác chiến dịch/chi nhánh/nhân viên của đối tác khác). | `JwtAuthGuard`, `RolesGuard`, kiểm tra `partnerId` sở hữu tại tầng service. |
| **NFR-03** | **An toàn thanh toán & Chống trùng lặp** | Một giao dịch thanh toán không được phép ghi nhận thành công hai lần hoặc phát hành trùng bộ mã voucher khi cổng thanh toán gửi lại thông báo (webhook/IPN lặp). Mọi webhook phải được xác minh tính hợp lệ của chữ ký, số tiền và loại tiền tệ trước khi chốt đơn. | `idempotencyKey` duy nhất trên `PaymentTransaction`, `PaymentWebhookEvent` kiểm tra `signatureValid`, xử lý chốt đơn tập trung qua `PaymentFinalizationService`. |
| **NFR-04** | **Toàn vẹn tồn kho** | Hệ thống không được phép bán vượt quá số lượng phát hành (`capacity`) của chiến dịch ngay cả khi nhiều khách hàng đặt mua đồng thời; tồn kho giữ chỗ phải được giải phóng tự động khi quá hạn thanh toán. | Giữ chỗ `InventoryReservation` có `expiresAt`, ràng buộc cập nhật nguyên tử và đối soát `capacity - soldQuantity - reservedStock`. |
| **NFR-05** | **Chống lạm dụng API** | Các endpoint công khai và xác thực cần được giới hạn tần suất gọi bất thường để bảo vệ hệ thống khỏi spam/brute-force. | `@nestjs/throttler`. |
| **NFR-06** | **Khả năng truy vết & Kiểm toán** | Mọi hành động quản trị quan trọng (duyệt đối tác, duyệt chiến dịch, khóa tài khoản, hoàn tiền) và thay đổi trạng thái khiếu nại/đổi mã phải được lưu vết lịch sử không thể chối bỏ (kèm thời gian và người thực hiện). | `AuditLog`, `ActivityLog`, `ComplaintEvent`, `VoucherUsageLog`. |
| **NFR-07** | **Chất lượng tìm kiếm** | Người dùng tìm kiếm với từ khóa không chính xác tuyệt đối hoặc từ đồng nghĩa phổ biến vẫn phải nhận được kết quả liên quan; hệ thống lưu vết truy vấn không có kết quả để cải thiện danh mục. | Tìm kiếm kết hợp full-text (`tsvector`), bảng từ đồng nghĩa (`SearchSynonym`), vector ngữ nghĩa (`pgvector` HNSW) và `SearchLog`. |
| **NFR-08** | **Đa ngôn ngữ & Khả dụng** | Giao diện người dùng phải hỗ trợ chuyển đổi ngôn ngữ Tiếng Việt (`vi`) và Tiếng Anh (`en`), hiển thị phản hồi rõ ràng trên thiết bị desktop và mobile. | `next-intl` (`messages/vi.json`, `messages/en.json`), Tailwind CSS responsive. |
