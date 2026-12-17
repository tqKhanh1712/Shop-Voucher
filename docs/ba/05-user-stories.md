# 05. Business Rules & User Stories

---

## 1. Quy tắc Nghiệp vụ (Business Rules)

| Mã Rule | Phân hệ | Mô tả quy tắc nghiệp vụ (đối chiếu từ code) |
| :--- | :--- | :--- |
| **BR-01** | Tài khoản | Đăng ký công khai chỉ cho phép vai trò `CUSTOMER` hoặc `PARTNER`, và bắt buộc cung cấp ít nhất `email` hoặc `phone` (duy nhất trên toàn hệ thống). Riêng `PARTNER` bắt buộc có `companyName` và `taxCode` duy nhất. |
| **BR-02** | Đối tác | Chỉ đối tác có `approvalStatus = APPROVED` và `accountStatus = ACTIVE` mới được phép tạo và vận hành chiến dịch voucher. |
| **BR-03** | Chiến dịch | Giá bán khuyến mãi (`salePrice`) phải nhỏ hơn giá gốc (`originalPrice`). |
| **BR-04** | Chiến dịch | Thời gian kết thúc bán (`saleEndTime`) phải sau thời gian bắt đầu bán (`saleStartTime`); thời gian kết thúc sử dụng (`usageEndTime`) phải sau thời gian bắt đầu sử dụng (`usageStartTime`). |
| **BR-05** | Chiến dịch | Chỉ chiến dịch đang ở trạng thái `DRAFT` hoặc `REJECTED` mới được phép gửi duyệt (`PENDING_APPROVAL`). |
| **BR-06** | Tồn kho | Số lượng tồn kho khả dụng tại một thời điểm được tính bằng: `available = capacity - (soldQuantity + reservedStock)`. Đơn hàng chỉ được tạo khi chiến dịch ở trạng thái `APPROVED`, đang trong cửa sổ bán và `available >= quantity`. |
| **BR-07** | Giữ chỗ | Khi tạo đơn hàng, hệ thống giữ chỗ tồn kho (`InventoryReservation`) với thời hạn hiệu lực **15 phút** (`reservationExpiresAt`). Quá hạn mà chưa thanh toán thành công, giữ chỗ bị giải phóng và `reservedStock` được hoàn trả. |
| **BR-08** | Thanh toán | Mỗi đơn hàng chỉ được phép có tối đa 1 `PaymentTransaction` ở trạng thái đang hoạt động (`CREATED` hoặc `PENDING`) tại một thời điểm. Mọi giao dịch đều gắn `idempotencyKey` duy nhất để chống ghi nhận trùng. |
| **BR-09** | Hoàn tiền | Chính sách hoàn tiền (`refundAllowed`, `refundWindowHours`, `refundPolicy`, `cancellationPolicy`, `policyVersion`) được sao chép (snapshot) sang `OrderItem` tại thời điểm tạo đơn. Yêu cầu hoàn tiền của khách hàng được xét duyệt dựa trên snapshot này. |
| **BR-10** | Chi nhánh | Chiến dịch chỉ được gán cho các chi nhánh thuộc quyền sở hữu của chính đối tác (`CampaignBranch`). Nhân viên (`PARTNER_STAFF`) chỉ được phép xác minh và đổi mã tại chi nhánh mà mình được phân công (`branchId`). |
| **BR-11** | Đổi voucher | Mã voucher chỉ được đổi khi `status = AVAILABLE`, nằm trong khoảng thời gian sử dụng (`usageStartTime`–`usageEndTime`) và chưa quá `expiresAt` của mã. |
| **BR-12** | Đa lần dùng | Nếu chiến dịch cấu hình `isMultiUse = true`, mã voucher được đổi nhiều lần cho tới khi số lượt trong `VoucherUsageLog` đạt `maxUsesPerCode`, khi đó trạng thái mã chuyển sang `USED`. Với voucher dùng 1 lần (`isMultiUse = false`), mã chuyển ngay sang `USED` sau lần đổi đầu tiên. |

---

## 2. User Stories & Acceptance Criteria (`Given-When-Then`)

### US-01: Đăng ký tài khoản Đối tác
> **Là** một doanh nghiệp/cửa hàng (Partner),  
> **tôi muốn** đăng ký tài khoản đối tác kèm thông tin công ty và mã số thuế,  
> **để** được Admin xét duyệt và mở bán voucher trên nền tảng.

- **AC-01 (Đăng ký hợp lệ)**:
  - **Given** tôi chưa có tài khoản và nhập đầy đủ `email`/`phone`, `password`, `companyName`, `taxCode` chưa tồn tại
  - **When** tôi gửi yêu cầu đăng ký với vai trò `PARTNER`
  - **Then** hệ thống tạo tài khoản `User` (`PENDING_VERIFICATION`) và hồ sơ `Partner` ở trạng thái `PENDING` chờ Admin phê duyệt.
- **AC-02 (Trùng mã số thuế)**:
  - **Given** `taxCode` đã được đăng ký trước đó bởi đối tác khác
  - **When** tôi gửi yêu cầu đăng ký
  - **Then** hệ thống từ chối và trả về thông báo xung đột dữ liệu (`409 Conflict`).

---

### US-02: Tạo & Gửi duyệt Chiến dịch Voucher
> **Là** một Đối tác đã được duyệt (`APPROVED`),  
> **tôi muốn** tạo chiến dịch voucher kèm giá khuyến mãi, thời gian bán/sử dụng và danh sách chi nhánh áp dụng rồi gửi duyệt,  
> **để** chiến dịch được Admin phê duyệt và hiển thị cho khách hàng mua.

- **AC-01 (Tạo & gửi duyệt thành công)**:
  - **Given** tài khoản đối tác của tôi đang ở trạng thái `APPROVED` và tôi sở hữu ít nhất 1 chi nhánh
  - **When** tôi tạo chiến dịch với `salePrice < originalPrice`, khung giờ hợp lệ, gán chi nhánh thuộc quyền sở hữu và bấm **Gửi duyệt**
  - **Then** chiến dịch chuyển từ `DRAFT` sang `PENDING_APPROVAL`.
- **AC-02 (Vi phạm quy tắc giá)**:
  - **Given** tôi nhập `salePrice >= originalPrice`
  - **When** tôi lưu chiến dịch
  - **Then** hệ thống từ chối và báo lỗi vi phạm quy tắc giá khuyến mãi (`BR-03`).

---

### US-03: Tìm kiếm & Lọc Voucher
> **Là** một Khách hàng,  
> **tôi muốn** tìm kiếm voucher theo từ khóa, danh mục hoặc tỉnh/thành phố,  
> **để** nhanh chóng tìm được ưu đãi phù hợp nhu cầu.

- **AC-01 (Tìm kiếm có kết quả)**:
  - **Given** hệ thống có các chiến dịch `APPROVED` đang trong thời gian mở bán và còn tồn kho
  - **When** tôi nhập từ khóa tìm kiếm hoặc chọn bộ lọc danh mục/tỉnh thành
  - **Then** hệ thống trả về danh sách voucher phù hợp và ghi nhận truy vấn vào `SearchLog`.
- **AC-02 (Tìm kiếm theo từ đồng nghĩa)**:
  - **Given** từ khóa tôi nhập có ánh xạ trong bảng `SearchSynonym`
  - **When** tôi thực hiện tìm kiếm
  - **Then** hệ thống mở rộng truy vấn theo từ đồng nghĩa để trả về các chiến dịch liên quan.

---

### US-04: Mua Voucher & Thanh toán qua Cổng thanh toán
> **Là** một Khách hàng,  
> **tôi muốn** đặt mua voucher từ giỏ hàng và thanh toán qua **Stripe, PayPal, ZaloPay hoặc MoMo**,  
> **để** nhận mã voucher điện tử trong ví (hoặc gửi tặng qua email) ngay sau khi thanh toán thành công.

- **AC-01 (Đặt đơn & Giữ chỗ thành công)**:
  - **Given** giỏ hàng của tôi có chiến dịch đang `APPROVED`, trong giờ bán và `available >= quantity`
  - **When** tôi xác nhận đặt hàng tại trang Checkout
  - **Then** hệ thống tăng `reservedStock`, tạo `Order` (`PENDING`/`UNPAID`) và giữ chỗ `InventoryReservation` trong **15 phút**.
- **AC-02 (Thanh toán thành công & Cấp mã)**:
  - **Given** đơn hàng đang giữ chỗ hợp lệ và tôi hoàn tất thanh toán trên **Stripe / PayPal / ZaloPay / MoMo**
  - **When** hệ thống nhận được Webhook/IPN/Capture hợp lệ với chữ ký và số tiền khớp
  - **Then** đơn hàng chuyển sang `CONFIRMED`/`PAID`, giữ chỗ chuyển thành `COMMITTED`, `soldQuantity` tăng lên, hệ thống phát hành bộ `VoucherCode` (`AVAILABLE`) và gửi email thông báo.
- **AC-03 (Thanh toán thất bại hoặc quá hạn giữ chỗ)**:
  - **Given** giao dịch thanh toán thất bại, bị hủy hoặc quá hạn **15 phút**
  - **When** cổng thanh toán trả kết quả lỗi hoặc job hết hạn giữ chỗ chạy
  - **Then** hệ thống giải phóng `InventoryReservation` (`RELEASED`/`EXPIRED`), hoàn trả `reservedStock` và không phát hành mã voucher.

---

### US-05: Xác minh & Đổi Voucher tại Chi nhánh
> **Là** một Nhân viên chi nhánh (`PARTNER_STAFF`),  
> **tôi muốn** quét QR hoặc nhập mã voucher của khách hàng để xác minh và đổi mã,  
> **để** áp dụng ưu đãi đúng quy định và ngăn chặn việc dùng lại mã đã sử dụng.

- **AC-01 (Đổi mã hợp lệ dùng 1 lần)**:
  - **Given** mã voucher ở trạng thái `AVAILABLE`, còn hạn sử dụng và chi nhánh của tôi nằm trong `CampaignBranch`
  - **When** tôi xác nhận đổi mã tại màn hình `/partner/redeem`
  - **Then** hệ thống ghi nhận `VoucherUsageLog` tại chi nhánh đó và chuyển trạng thái mã sang `USED`.
- **AC-02 (Từ chối mã đã dùng / hết hạn / sai chi nhánh)**:
  - **Given** mã voucher đã ở trạng thái `USED`, đã quá hạn sử dụng, bị `LOCKED`, hoặc không áp dụng tại chi nhánh hiện tại
  - **When** tôi thực hiện xác minh hoặc đổi mã
  - **Then** hệ thống từ chối thao tác và hiển thị lý do cụ thể (nếu quá hạn thì cập nhật trạng thái mã thành `EXPIRED`).

---

### US-06: Yêu cầu Hoàn tiền theo Chính sách Snapshot
> **Là** một Khách hàng,  
> **tôi muốn** gửi yêu cầu hoàn tiền cho đơn hàng đủ điều kiện,  
> **để** được hoàn lại tiền theo đúng chính sách tại thời điểm tôi đặt mua.

- **AC-01 (Yêu cầu hoàn tiền hợp lệ)**:
  - **Given** đơn hàng đã `PAID`, các mã voucher chưa sử dụng, `refundAllowedSnapshot = true` và đang trong thời hạn `refundDeadlineAt`
  - **When** tôi gửi yêu cầu hoàn tiền (`POST /orders/:id/refund`)
  - **Then** hệ thống kiểm tra điều kiện theo snapshot trên `OrderItem` và xử lý quy trình hoàn tiền (`PaymentRefund`).
