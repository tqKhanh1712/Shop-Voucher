# 06. Dữ liệu (ERD, Data Dictionary) & Giao diện (Wireframes)

> **Nguồn đối chiếu**: Toàn bộ 28 models và 15 enums trong [schema.prisma](file:///D:/CV/project_CV/Shop-Voucher/apps/api/prisma/schema.prisma), cùng danh sách màn hình thực tế trong `apps/web/app/[locale]/`.

---

## 1. Sơ đồ ERD (Chia theo 5 cụm nghiệp vụ — Tổng 28 Models)

Do cơ sở dữ liệu gồm **28 bảng (models)**, ERD được chia thành **5 cụm** để đảm bảo rõ ràng, dễ theo dõi mối quan hệ khóa ngoại:

1. **Cụm 1 — Tài khoản & Đối tác (4 models)**: `User`, `AuthSession`, `Partner`, `Branch`
2. **Cụm 2 — Danh mục, Chiến dịch & Tìm kiếm (8 models)**: `VoucherCampaign`, `CatalogBrand`, `VoucherCategory`, `CampaignBrand`, `CampaignCategory`, `CampaignBranch`, `SearchSynonym`, `SearchLog`
3. **Cụm 3 — Giỏ hàng, Đơn hàng & Thanh toán (7 models)**: `CartItem`, `Order`, `OrderItem`, `InventoryReservation`, `PaymentTransaction`, `PaymentWebhookEvent`, `PaymentRefund`
4. **Cụm 4 — Mã Voucher & Đổi mã (2 models)**: `VoucherCode`, `VoucherUsageLog`
5. **Cụm 5 — Hậu mãi, Nội dung & Kiểm toán (7 models)**: `VoucherReview`, `Complaint`, `ComplaintMessage`, `ComplaintEvent`, `ContentEntry`, `AuditLog`, `ActivityLog`

### 1.1. Cụm 1 & Cụm 2: Tài khoản, Đối tác & Chiến dịch Voucher

```mermaid
erDiagram
  User ||--o{ AuthSession : "has"
  User ||--o| Partner : "partnerProfile"
  Partner ||--o{ Branch : "owns"
  Partner ||--o{ User : "staff"
  Branch ||--o{ User : "assignedStaff"
  Partner ||--o{ VoucherCampaign : "creates"

  VoucherCampaign ||--o{ CampaignBranch : "appliesAt"
  Branch ||--o{ CampaignBranch : "hosts"
  VoucherCampaign ||--o| CampaignBrand : "primaryBrand"
  CatalogBrand ||--o{ CampaignBrand : "linkedTo"
  VoucherCampaign ||--o| CampaignCategory : "primaryCategory"
  VoucherCategory ||--o{ CampaignCategory : "categorizes"
  VoucherCategory ||--o{ VoucherCategory : "parentChild"
```

### 1.2. Cụm 3 & Cụm 4: Giỏ hàng, Đơn hàng, Thanh toán & Đổi mã

```mermaid
erDiagram
  User ||--o{ CartItem : "carts"
  VoucherCampaign ||--o{ CartItem : "inCart"

  User ||--o{ Order : "places"
  Order ||--|{ OrderItem : "contains"
  VoucherCampaign ||--o{ OrderItem : "orderedIn"

  Order ||--o{ InventoryReservation : "reserves"
  VoucherCampaign ||--o{ InventoryReservation : "lockedBy"

  Order ||--o| PaymentTransaction : "paidBy"
  PaymentTransaction ||--o{ PaymentWebhookEvent : "receives"
  PaymentTransaction ||--o{ PaymentRefund : "refunds"

  OrderItem ||--o{ VoucherCode : "issues"
  User ||--o{ VoucherCode : "owns"
  VoucherCode ||--o{ VoucherUsageLog : "redeemedIn"
  Branch ||--o{ VoucherUsageLog : "redeemedAt"
```

### 1.3. Cụm 5: Hậu mãi, Nội dung & Nhật ký

```mermaid
erDiagram
  User ||--o{ VoucherReview : "writes"
  VoucherCampaign ||--o{ VoucherReview : "receives"

  User ||--o{ Complaint : "files"
  Order ||--o{ Complaint : "aboutOrder"
  OrderItem ||--o{ Complaint : "aboutItem"
  VoucherCode ||--o{ Complaint : "aboutCode"
  VoucherCampaign ||--o{ Complaint : "aboutCampaign"
  Partner ||--o{ Complaint : "againstPartner"
  Complaint ||--o{ ComplaintMessage : "hasMessages"
  Complaint ||--o{ ComplaintEvent : "hasEvents"

  User ||--o{ ContentEntry : "manages"
  User ||--o{ AuditLog : "adminActions"
  User ||--o{ ActivityLog : "actorLogs"
```

---

## 2. Data Dictionary (Các bảng cốt lõi)

### 2.1. `Users` (Model `User`)
| Cột (`@map`) | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `user_id` | `UUID` | PK | Định danh duy nhất người dùng |
| `email` | `VARCHAR(255)` | Unique, Nullable | Email đăng nhập/nhận thông báo |
| `phone` | `VARCHAR(20)` | Unique, Nullable | Số điện thoại |
| `password_hash` | `VARCHAR(255)` | NOT NULL | Mật khẩu đã băm (bcrypt) |
| `role` | `UserRole` | NOT NULL | `CUSTOMER`, `PARTNER`, `PARTNER_STAFF`, `ADMIN` |
| `partner_id` | `UUID` | FK → `Partners`, Nullable | Đối tác chủ quản (với `PARTNER_STAFF`) |
| `branch_id` | `UUID` | FK → `Branches`, Nullable | Chi nhánh được phân công (với `PARTNER_STAFF`) |
| `status` | `UserStatus` | Default `PENDING_VERIFICATION` | `ACTIVE`, `LOCKED`, `PENDING_VERIFICATION` |

### 2.2. `Partners` & `Branches`
| Bảng | Cột chính | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- | :--- |
| `Partners` | `partner_id` | `UUID` | PK, FK → `Users` | Định danh đối tác (1-1 với tài khoản `PARTNER`) |
| `Partners` | `company_name` | `VARCHAR(255)` | NOT NULL | Tên doanh nghiệp / cửa hàng |
| `Partners` | `tax_code` | `VARCHAR(50)` | Unique, NOT NULL | Mã số thuế doanh nghiệp |
| `Partners` | `approval_status` | `PartnerApprovalStatus` | Default `PENDING` | `PENDING`, `APPROVED`, `REJECTED` |
| `Partners` | `account_status` | `PartnerAccountStatus` | Default `ACTIVE` | `ACTIVE`, `LOCKED` |
| `Branches` | `branch_id` | `UUID` | PK | Định danh chi nhánh |
| `Branches` | `partner_id` | `UUID` | FK → `Partners` | Đối tác sở hữu chi nhánh |
| `Branches` | `province_code` | `CHAR(2)` | Nullable | Mã tỉnh/thành phố phục vụ lọc theo khu vực |

### 2.3. `Voucher_Campaigns` (Model `VoucherCampaign`)
| Cột (`@map`) | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `campaign_id` | `UUID` | PK | Định danh chiến dịch |
| `partner_id` | `UUID` | FK → `Partners` | Đối tác phát hành |
| `title` | `VARCHAR(255)` | NOT NULL | Tên chiến dịch voucher |
| `original_price` | `DECIMAL(12,2)` | NOT NULL | Giá gốc |
| `sale_price` | `DECIMAL(12,2)` | NOT NULL | Giá bán khuyến mãi (`< original_price`) |
| `sale_start_time` / `sale_end_time` | `TIMESTAMPTZ` | NOT NULL | Cửa sổ thời gian mở bán |
| `usage_start_time` / `usage_end_time` | `TIMESTAMPTZ` | NOT NULL | Cửa sổ thời gian hiệu lực sử dụng |
| `capacity` | `INT` | NOT NULL | Tổng số lượng phát hành tối đa |
| `sold_quantity` | `INT` | Default `0` | Số lượng đã bán thành công |
| `reserved_stock` | `INT` | Default `0` | Số lượng đang được giữ chỗ chờ thanh toán |
| `status` | `VoucherStatus` | Default `DRAFT` | `DRAFT`, `PENDING_APPROVAL`, `APPROVED`, `REJECTED`, `PAUSED`, `EXPIRED`, `SOLD_OUT` |
| `is_multi_use` / `max_uses_per_code` | `BOOLEAN` / `INT` | Default `false` / Nullable | Cho phép 1 mã đổi nhiều lần và số lần tối đa |
| `refund_allowed` / `refund_window_hours` | `BOOLEAN` / `INT` | Default `false` / Nullable | Chính sách cho phép hoàn tiền & thời hạn hoàn |

### 2.4. `Orders`, `Order_Items` & `Inventory_Reservations`
| Bảng | Cột chính | Kiểu dữ liệu | Mô tả |
| :--- | :--- | :--- | :--- |
| `Orders` | `order_id`, `order_code` | `UUID` (PK), `VARCHAR(32)` (Unique) | Mã đơn hàng (`ORD-...`) |
| `Orders` | `total_amount`, `base_currency` | `DECIMAL(12,2)`, `CHAR(3)` | Tổng tiền đơn hàng (mặc định `VND`) |
| `Orders` | `selected_payment_provider` | `PaymentProviderType` | `STRIPE`, `PAYPAL`, `ZALOPAY`, `MOMO` |
| `Orders` | `order_status` / `payment_status` | `OrderStatus` / `PaymentStatus` | Trạng thái đơn (`PENDING`/`CONFIRMED`/`CANCELLED`) và thanh toán |
| `Orders` | `reservation_expires_at` | `TIMESTAMPTZ` | Thời hạn giữ chỗ (15 phút từ lúc tạo đơn) |
| `Orders` | `is_gift`, `recipient_email` | `BOOLEAN`, `VARCHAR(255)` | Mua tặng quà và email người nhận |
| `Order_Items` | `unit_price`, `quantity` | `DECIMAL(12,2)`, `INT` | Đơn giá và số lượng tại thời điểm đặt |
| `Order_Items` | `refund_allowed_snapshot`, `refund_deadline_at` | `BOOLEAN`, `TIMESTAMPTZ` | Snapshot chính sách hoàn tiền tại thời điểm đặt |
| `Inventory_Reservations` | `status`, `expires_at`, `quantity` | `ReservationStatus`, `TIMESTAMPTZ`, `INT` | `ACTIVE`, `COMMITTED`, `RELEASED`, `EXPIRED` |

### 2.5. `Payment_Transactions`, `Payment_Webhook_Events` & `Payment_Refunds`
| Bảng | Cột chính | Kiểu dữ liệu | Mô tả |
| :--- | :--- | :--- | :--- |
| `Payment_Transactions` | `payment_id`, `order_id`, `provider` | `UUID`, `UUID`, `PaymentProviderType` | Giao dịch thanh toán gắn với đơn hàng |
| `Payment_Transactions` | `idempotency_key` | `VARCHAR(100)` (Unique) | Khóa chống tạo/chốt trùng giao dịch |
| `Payment_Transactions` | `status` | `PaymentTransactionStatus` | `CREATED`, `PENDING`, `SUCCEEDED`, `FAILED`, `CANCELLED`, `EXPIRED`, `REFUND_PENDING`, `REFUNDED` |
| `Payment_Transactions` | `request_amount_minor`, `request_currency` | `BIGINT`, `CHAR(3)` | Số tiền & tiền tệ gửi sang cổng thanh toán |
| `Payment_Webhook_Events` | `provider_event_id`, `signature_valid`, `processing_status` | `VARCHAR(255)`, `BOOLEAN`, `Enum` | Lưu vết webhook chống xử lý trùng và kiểm tra chữ ký |
| `Payment_Refunds` | `refund_id`, `amount_minor`, `status`, `reason` | `UUID`, `BIGINT`, `PaymentRefundStatus`, `VARCHAR` | Yêu cầu và trạng thái hoàn tiền |

### 2.6. `Voucher_Codes` & `Voucher_Usage_Log`
| Bảng | Cột chính | Kiểu dữ liệu | Mô tả |
| :--- | :--- | :--- | :--- |
| `Voucher_Codes` | `code_id`, `unique_code` | `UUID` (PK), `VARCHAR(64)` (Unique) | Mã voucher duy nhất phát hành cho khách |
| `Voucher_Codes` | `status`, `issued_at`, `expires_at` | `VoucherCodeStatus`, `TIMESTAMPTZ` | `AVAILABLE`, `USED`, `EXPIRED`, `CANCELLED`, `LOCKED` |
| `Voucher_Usage_Log` | `usage_id`, `code_id`, `branch_id`, `used_at` | `UUID`, `UUID`, `UUID`, `TIMESTAMPTZ` | Lịch sử mỗi lần đổi mã tại chi nhánh cụ thể |

---

## 3. Danh sách Màn hình Chính & Đặc tả Wireframe (Figma Reference)

> **Link Figma Wireframes**: `[TODO: Chèn link Figma file tại đây]`

| Nhóm | Route (`apps/web`) | Mục đích & Thành phần giao diện chính |
| :--- | :--- | :--- |
| **Public** | `/` | Trang chủ: Thanh tìm kiếm thông minh, bộ lọc danh mục/tỉnh thành/đối tác, banner CMS, lưới thẻ chiến dịch voucher. |
| **Public** | `/voucher/[id]` | Chi tiết chiến dịch: Ảnh, giá gốc/giá bán, số lượng còn lại, chi nhánh áp dụng, chính sách hoàn/hủy, đánh giá, nút Thêm giỏ / Mua ngay. |
| **Auth** | `/login`, `/register` | Đăng nhập; Đăng ký (chuyển tab Customer / Partner kèm nhập tên công ty & MST). |
| **Customer** | `/cart`, `/checkout` | Giỏ hàng (chọn sản phẩm, chỉnh số lượng); Checkout (thông tin tặng quà `isGift`, chọn cổng Stripe / PayPal / ZaloPay / MoMo). |
| **Customer** | `/payments/return/[provider]` | Trang chờ kết quả thanh toán (polling trạng thái) và điều hướng về Ví / Đơn hàng. |
| **Customer** | `/customer/vouchers`, `/customer/orders` | Ví voucher (hiển thị mã QR, trạng thái, hạn dùng); Lịch sử đơn hàng & nút yêu cầu hoàn tiền. |
| **Partner** | `/partner/vouchers`, `/partner/vouchers/new` | Quản lý chiến dịch; Form tạo/sửa chiến dịch (giá, khung giờ, chi nhánh áp dụng, multi-use, chính sách hoàn). |
| **Partner / Staff** | `/partner/redeem` | Màn hình đổi mã tại quầy: quét QR bằng camera (`html5-qrcode`) hoặc nhập mã, hiển thị kết quả Verify và nút Xác nhận đổi. |
| **Admin** | `/admin`, `/admin/partners`, `/admin/vouchers` | Dashboard tổng quan; Duyệt/khóa đối tác; Duyệt/từ chối/quản lý chiến dịch voucher. |
