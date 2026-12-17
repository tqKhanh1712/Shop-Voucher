# 03. Sơ đồ & Đặc tả Use Case (`Use Cases`)

> **Tài liệu sơ đồ gốc (draw.io)**: [use-case-overview.drawio](./diagrams/use-case-overview.drawio)

---

## 1. Sơ đồ Use Case Tổng quan

```mermaid
flowchart LR
  Guest["Guest / Customer"]
  Partner["Partner"]
  Staff["Partner Staff"]
  Admin["Admin"]
  PG["Payment Gateways\n(Stripe, PayPal, ZaloPay, MoMo)"]
  Email["Email Service"]

  subgraph System["Hệ thống Shop-Voucher"]
    UC1(["UC-01: Đăng ký & Xác thực tài khoản"])
    UC2(["UC-02: Tạo & Gửi duyệt chiến dịch voucher"])
    UC3(["UC-03: Tìm kiếm & Lọc voucher"])
    UC4(["UC-04: Mua voucher (Giỏ hàng → Thanh toán)"])
    UC5(["UC-05: Xác minh & Đổi voucher tại chi nhánh"])
    UC6(["Xem ví voucher & Yêu cầu hoàn tiền"])
    UC7(["Quản lý chi nhánh & Nhân viên"])
    UC8(["Phê duyệt Đối tác & Chiến dịch"])
    UC9(["Đánh giá & Khiếu nại đa bên"])
    UC10(["Quản trị Danh mục, CMS & Audit Log"])
  end

  Guest --- UC1
  Guest --- UC3
  Guest --- UC4
  Guest --- UC6
  Guest --- UC9

  Partner --- UC1
  Partner --- UC2
  Partner --- UC7
  Partner --- UC5
  Partner --- UC9

  Staff --- UC5

  Admin --- UC8
  Admin --- UC9
  Admin --- UC10

  UC4 --- PG
  UC1 --- Email
  UC4 --- Email
```

---

## 2. Đặc tả 5 Use Case Chính

### UC-01: Đăng ký & Xác thực tài khoản

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Mã Use Case** | `UC-01` (Liên kết `FR-01`, `FR-02`) |
| **Actor chính** | Khách vãng lai (`Guest` đăng ký làm `CUSTOMER` hoặc `PARTNER`) |
| **Actor phụ** | Dịch vụ Email (`Email Service`), `Admin` (với hồ sơ `PARTNER`) |
| **Tiền điều kiện** | Người dùng chưa đăng nhập; có ít nhất email hoặc số điện thoại hợp lệ chưa tồn tại trong hệ thống. |
| **Hậu điều kiện** | Tài khoản `User` được tạo trong hệ thống (`CUSTOMER` ở trạng thái `ACTIVE`; `PARTNER` ở trạng thái `PENDING_VERIFICATION` kèm hồ sơ `Partner` ở `PENDING` chờ Admin duyệt). |

**Luồng chính (Main Flow)**:
1. Người dùng truy cập `/register`, chọn loại tài khoản (`CUSTOMER` hoặc `PARTNER`) và nhập thông tin (`email`/`phone`, `password`, `fullName`; nếu là `PARTNER` nhập thêm `companyName`, `taxCode`, `representative`).
2. Hệ thống kiểm tra hợp lệ dữ liệu đầu vào, kiểm tra không trùng `email`/`phone` (và `taxCode` nếu là `PARTNER`).
3. Hệ thống mã hóa mật khẩu và tạo bản ghi `User` trong transaction (nếu là `PARTNER` tạo đồng thời bản ghi `Partner` với `approvalStatus = PENDING`).
4. Hệ thống trả về thông tin tài khoản vừa tạo; người dùng có thể yêu cầu gửi mã xác thực (`request-account-verification`) và nhập mã (`verify-account`) khi cần kích hoạt.

**Luồng ngoại lệ (Exception Flows)**:
- **E1 (Thiếu định danh)**: Không cung cấp cả `email` lẫn `phone` → Hệ thống từ chối (`400 Bad Request`).
- **E2 (Trùng dữ liệu)**: `email`, `phone` hoặc `taxCode` đã tồn tại → Hệ thống báo lỗi xung đột (`409 Conflict`).
- **E3 (Sai vai trò công khai)**: Cố tình gửi `role` khác `CUSTOMER`/`PARTNER` (như `ADMIN`) → Hệ thống từ chối (`400 Bad Request`).
- **E4 (Thiếu thông tin doanh nghiệp)**: Đăng ký `PARTNER` nhưng thiếu `companyName` hoặc `taxCode` → Hệ thống từ chối (`400 Bad Request`).

---

### UC-02: Tạo & Gửi duyệt Chiến dịch Voucher

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Mã Use Case** | `UC-02` (Liên kết `FR-17`, `FR-18`) |
| **Actor chính** | Đối tác (`PARTNER`) |
| **Actor phụ** | Quản trị viên (`ADMIN` - thực hiện phê duyệt sau khi gửi) |
| **Tiền điều kiện** | Đối tác đã đăng nhập và hồ sơ `Partner` đang ở trạng thái `approvalStatus = APPROVED`. Đối tác đã có ít nhất 1 chi nhánh (`Branch`). |
| **Hậu điều kiện** | Chiến dịch `VoucherCampaign` được lưu với danh sách chi nhánh áp dụng (`CampaignBranch`) và chuyển sang trạng thái `PENDING_APPROVAL` chờ Admin duyệt. |

**Luồng chính (Main Flow)**:
1. Đối tác truy cập `/partner/vouchers/new`, nhập thông tin chiến dịch: tiêu đề, mô tả, điều kiện sử dụng, `originalPrice`, `salePrice`, khung giờ bán (`saleStartTime`–`saleEndTime`), khung giờ sử dụng (`usageStartTime`–`usageEndTime`), `capacity`, cấu hình dùng nhiều lần (`isMultiUse`, `maxUsesPerCode`), chính sách hoàn tiền và chọn các chi nhánh áp dụng (`branchIds`).
2. Hệ thống kiểm tra: đối tác đã `APPROVED`, `salePrice < originalPrice`, `saleEndTime > saleStartTime`, `usageEndTime > usageStartTime`, và toàn bộ `branchIds` thuộc quyền sở hữu của đối tác.
3. Hệ thống tạo chiến dịch ở trạng thái `DRAFT` và liên kết `CampaignBranch`.
4. Đối tác nhấn **Gửi duyệt** (`POST /vouchers/:id/submit`). Hệ thống chuyển trạng thái chiến dịch sang `PENDING_APPROVAL`.

**Luồng ngoại lệ (Exception Flows)**:
- **E1 (Đối tác chưa được duyệt)**: `approvalStatus != APPROVED` → Hệ thống từ chối (`403 Forbidden`).
- **E2 (Vi phạm quy tắc giá/thời gian)**: `salePrice >= originalPrice` hoặc thời gian kết thúc `<=` thời gian bắt đầu → Hệ thống báo lỗi (`400 Bad Request`).
- **E3 (Chi nhánh không hợp lệ)**: Có `branchId` không thuộc đối tác → Hệ thống từ chối (`400 Bad Request`).
- **E4 (Trạng thái không hợp lệ khi gửi duyệt)**: Chiến dịch không ở trạng thái `DRAFT` hoặc `REJECTED` → Không cho phép gửi duyệt (`400 Bad Request`).

---

### UC-03: Tìm kiếm & Lọc Voucher

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Mã Use Case** | `UC-03` (Liên kết `FR-07`, `FR-08`) |
| **Actor chính** | Khách vãng lai (`Guest`) hoặc Khách hàng (`CUSTOMER`) |
| **Tiền điều kiện** | Hệ thống có các chiến dịch voucher ở trạng thái `APPROVED` và đang trong thời gian mở bán. |
| **Hậu điều kiện** | Hiển thị danh sách voucher phù hợp; ghi nhận truy vấn vào `SearchLog` (và ghi nhận `clickedProductId` nếu người dùng bấm vào kết quả). |

**Luồng chính (Main Flow)**:
1. Người dùng truy cập trang chủ `/` hoặc trang khám phá, nhập từ khóa tìm kiếm và/hoặc chọn bộ lọc (danh mục, tỉnh/thành phố, đối tác, khoảng giá, sắp xếp).
2. Hệ thống tiền xử lý truy vấn, mở rộng từ đồng nghĩa từ `SearchSynonym` và thực hiện tìm kiếm kết hợp (từ khóa + ngữ nghĩa) trên các chiến dịch `APPROVED` còn mở bán và còn tồn kho khả dụng.
3. Hệ thống trả về danh sách kết quả phân trang và ghi nhận bản ghi `SearchLog`.
4. Người dùng bấm vào một chiến dịch để xem chi tiết tại `/voucher/[id]` (ghi nhận sự kiện click tìm kiếm nếu xuất phát từ kết quả search).

**Luồng ngoại lệ (Exception Flows)**:
- **E1 (Không có kết quả phù hợp)**: Hệ thống trả về danh sách rỗng (`resultCount = 0`), vẫn ghi nhận vào `SearchLog` để phục vụ phân tích nhu cầu chưa được đáp ứng.

---

### UC-04: Mua Voucher (Giỏ hàng → Thanh toán → Phát hành mã)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Mã Use Case** | `UC-04` (Liên kết `FR-10`, `FR-11`, `FR-14`, `FR-15`, `FR-16`) |
| **Actor chính** | Khách hàng (`CUSTOMER`) |
| **Actor phụ** | Cổng thanh toán (`Stripe`, `PayPal`, `ZaloPay`, `MoMo`), Dịch vụ Email |
| **Tiền điều kiện** | Khách hàng đã đăng nhập (`ACTIVE`), có ít nhất 1 sản phẩm hợp lệ trong giỏ hàng (`CartItem`). |
| **Hậu điều kiện** | Đơn hàng chuyển sang `CONFIRMED` / `PAID`; tồn kho giữ chỗ chuyển thành `soldQuantity`; bộ mã `VoucherCode` được phát hành vào ví khách hàng (hoặc gửi email người nhận nếu `isGift = true`). |

**Luồng chính (Main Flow)**:
1. Khách hàng chọn sản phẩm từ giỏ hàng `/cart`, chuyển sang `/checkout`, tùy chọn thông tin quà tặng (`isGift`, `recipientEmail`, `recipientNote`) và chọn cổng thanh toán (`STRIPE`, `PAYPAL`, `ZALOPAY`, `MOMO`).
2. Khách hàng xác nhận đặt hàng (`POST /orders`). Hệ thống khóa bản ghi người dùng và chiến dịch liên quan, kiểm tra chiến dịch đang `APPROVED`, trong thời gian bán và còn đủ tồn khả dụng (`capacity - soldQuantity - reservedStock >= quantity`).
3. Hệ thống tăng `reservedStock`, tạo `Order` (`PENDING`, `UNPAID`), `OrderItem` (lưu snapshot chính sách hoàn tiền), `InventoryReservation` (`ACTIVE`, hạn 15 phút), và xóa item khỏi giỏ hàng.
4. Hệ thống khởi tạo giao dịch `PaymentTransaction` (`POST /payments/:orderId`) với `idempotencyKey` duy nhất và chuyển hướng khách hàng sang trang thanh toán của cổng đã chọn.
5. Khách hàng hoàn tất thanh toán. Cổng thanh toán gửi Webhook/IPN (hoặc Capture với PayPal) về hệ thống.
6. Hệ thống xác minh chữ ký, số tiền, tiền tệ; chốt giao dịch thành `SUCCEEDED`, cập nhật đơn thành `CONFIRMED`/`PAID`, chuyển giữ chỗ thành `COMMITTED`, tăng `soldQuantity`, sinh bộ `VoucherCode` (`AVAILABLE`) và gửi email thông báo.

**Luồng ngoại lệ (Exception Flows)**:
- **E1 (Giỏ hàng trống hoặc chiến dịch ngừng bán)**: Hệ thống báo lỗi (`400 Bad Request`) và không tạo đơn.
- **E2 (Không đủ tồn kho khả dụng)**: `available < quantity` → Hệ thống báo số lượng còn lại và từ chối tạo đơn.
- **E3 (Thanh toán thất bại / Hủy / Quá hạn giữ chỗ 15 phút)**: Giao dịch chuyển `FAILED`/`CANCELLED`/`EXPIRED`; `InventoryReservation` được giải phóng (`RELEASED`/`EXPIRED`) để hoàn trả `reservedStock`.
- **E4 (Webhook gửi lặp hoặc sai chữ ký)**: Sai chữ ký/số tiền bị từ chối và ghi log; webhook trùng lặp được bỏ qua nhờ cơ chế idempotency, không phát hành trùng mã.

---

### UC-05: Xác minh & Đổi Voucher tại Chi nhánh

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Mã Use Case** | `UC-05` (Liên kết `FR-20`) |
| **Actor chính** | Nhân viên chi nhánh (`PARTNER_STAFF`) hoặc Đối tác (`PARTNER`) |
| **Actor phụ** | Khách hàng (`CUSTOMER` - người xuất trình mã QR/mã ký tự) |
| **Tiền điều kiện** | Nhân viên/Đối tác đã đăng nhập và thuộc đúng đối tác sở hữu chiến dịch (`PARTNER_STAFF` phải được gán đúng `branchId` thực hiện đổi). |
| **Hậu điều kiện** | Tạo bản ghi `VoucherUsageLog` tại chi nhánh tương ứng; mã voucher chuyển sang `USED` (nếu dùng 1 lần hoặc đã đạt `maxUsesPerCode`), hoặc giữ `AVAILABLE` (nếu là `isMultiUse` và chưa đạt giới hạn). |

**Luồng chính (Main Flow)**:
1. Tại quầy, khách hàng xuất trình mã QR hoặc chuỗi `uniqueCode`. Nhân viên mở màn hình `/partner/redeem`, quét QR hoặc nhập mã.
2. Hệ thống gọi `GET /vouchers/redeem/verify/:code` để kiểm tra quyền sở hữu đối tác, chi nhánh áp dụng, trạng thái mã, hạn sử dụng và lịch sử đã dùng (`usageLogs`), hiển thị kết quả đủ điều kiện (`redeemable`) cho nhân viên.
3. Nhân viên xác nhận đổi mã (`POST /vouchers/redeem` kèm `uniqueCode` và `branchId`).
4. Hệ thống khóa dòng `VoucherCode` (`FOR UPDATE`) trong transaction để chống quét trùng đồng thời, kiểm tra lại toàn bộ điều kiện hợp lệ.
5. Hệ thống ghi nhận `VoucherUsageLog` và cập nhật trạng thái `VoucherCode` (`USED` hoặc giữ `AVAILABLE` nếu còn lượt dùng), trả về kết quả đổi mã thành công.

**Luồng ngoại lệ (Exception Flows)**:
- **E1 (Mã không tồn tại)**: Hệ thống báo không tìm thấy (`404 Not Found`).
- **E2 (Sai đối tác hoặc sai chi nhánh)**: Mã thuộc đối tác khác, hoặc chi nhánh hiện tại không nằm trong `CampaignBranch`, hoặc `PARTNER_STAFF` thao tác ngoài chi nhánh được phân công → Hệ thống từ chối (`403 Forbidden` / `400 Bad Request`).
- **E3 (Mã hết hạn)**: Vượt quá `expiresAt` của mã hoặc `usageEndTime` của chiến dịch → Hệ thống cập nhật trạng thái mã thành `EXPIRED` và từ chối đổi.
- **E4 (Mã đã sử dụng / Bị khóa / Đã hủy)**: Trạng thái là `USED`, `LOCKED`, `CANCELLED` hoặc đã đạt `maxUsesPerCode` → Hệ thống từ chối đổi (`400 Bad Request`).
