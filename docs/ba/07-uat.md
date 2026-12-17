# 07. Kiểm thử Chấp nhận Người dùng (`UAT & Traceability Matrix`)

> **Mục đích**: Thiết lập ma trận truy vết yêu cầu (**RTM — Requirements Traceability Matrix**) liên kết từ Yêu cầu Chức năng (`FR`) / Quy tắc Nghiệp vụ (`BR`) sang các ca kiểm thử nghiệm thu (`UAT-TC`).  
> **Tham chiếu kiểm thử tự động**: Xem thêm [TEST_AUTOMATION_GUIDE.md](../../testing/TEST_AUTOMATION_GUIDE.md) và các file `*.spec.ts` trong `apps/api/src/`.  
> **Lưu ý trung thực dữ liệu**: Cột *Kết quả thực tế* được để trạng thái `Pending UAT` để bạn điền sau khi chạy kiểm thử thực tế trên môi trường demo/staging.

---

## Ma trận Truy vết Yêu cầu (RTM)

| Mã FR / BR | Mã Test Case | Kịch bản kiểm thử (Test Scenario) | Kết quả mong đợi (Expected Result) | Kết quả thực tế (Actual Result) |
| :--- | :--- | :--- | :--- | :--- |
| **FR-01, BR-01** | `UAT-AUTH-01` | Đăng ký tài khoản `CUSTOMER` với email hợp lệ chưa tồn tại. | Tạo `User` với `status = ACTIVE`, không lưu mật khẩu dạng plaintext. | `Pending UAT` |
| **FR-01, BR-01** | `UAT-AUTH-02` | Đăng ký tài khoản `PARTNER` với `companyName` và `taxCode` hợp lệ. | Tạo `User` (`PENDING_VERIFICATION`) và `Partner` (`approvalStatus = PENDING`). | `Pending UAT` |
| **FR-01, BR-01** | `UAT-AUTH-03` | Đăng ký trùng email hoặc trùng `taxCode`. | Hệ thống từ chối (`409 Conflict`), thông báo trùng dữ liệu. | `Pending UAT` |
| **FR-03, NFR-02** | `UAT-AUTH-04` | Đăng nhập sai mật khẩu hoặc tài khoản đang bị `LOCKED`. | Từ chối đăng nhập, không cấp token/session. | `Pending UAT` |
| **FR-17, BR-02, BR-03** | `UAT-VOU-01` | Partner chưa được duyệt (`PENDING`) hoặc nhập `salePrice >= originalPrice` khi tạo chiến dịch. | Từ chối (`403 Forbidden` / `400 Bad Request`), không tạo chiến dịch. | `Pending UAT` |
| **FR-17, FR-18, BR-05** | `UAT-VOU-02` | Partner tạo chiến dịch hợp lệ (`DRAFT`), gửi duyệt (`PENDING_APPROVAL`) và Admin bấm Phê duyệt. | Chiến dịch chuyển sang `APPROVED` và hiển thị trên trang chủ công khai. | `Pending UAT` |
| **FR-07, FR-08** | `UAT-CAT-01` | Khách hàng tìm kiếm từ khóa có trong `SearchSynonym` và lọc theo danh mục/tỉnh thành. | Trả về danh sách chiến dịch `APPROVED` phù hợp và ghi `SearchLog`. | `Pending UAT` |
| **FR-10, FR-11, BR-06** | `UAT-ORD-01` | Khách hàng đặt mua vượt quá số lượng khả dụng (`capacity - soldQuantity - reservedStock`). | Hệ thống báo không đủ tồn kho và từ chối tạo đơn. | `Pending UAT` |
| **FR-11, BR-07** | `UAT-ORD-02` | Khách hàng checkout hợp lệ từ giỏ hàng. | Tạo `Order` (`PENDING`/`UNPAID`), tăng `reservedStock`, tạo `InventoryReservation` hạn 15 phút, lưu snapshot chính sách trên `OrderItem`. | `Pending UAT` |
| **FR-14, FR-16, BR-08** | `UAT-PAY-01` | Thanh toán thành công qua một trong 4 cổng (**Stripe / PayPal / ZaloPay / MoMo**) và nhận Webhook/IPN hợp lệ. | Đơn chuyển `CONFIRMED`/`PAID`, reservation `COMMITTED`, tăng `soldQuantity`, phát hành đúng số lượng `VoucherCode` và gửi email. | `Pending UAT` |
| **FR-16, NFR-03** | `UAT-PAY-02` | Cổng thanh toán gửi lặp lại Webhook cùng sự kiện đã xử lý hoặc gửi sai chữ ký. | Webhook sai chữ ký bị từ chối; webhook lặp bị bỏ qua, không phát hành trùng `VoucherCode`. | `Pending UAT` |
| **FR-14, BR-07** | `UAT-PAY-03` | Thanh toán thất bại hoặc quá hạn giữ chỗ 15 phút. | Giải phóng `InventoryReservation` (`RELEASED`/`EXPIRED`), hoàn trả `reservedStock`, không cấp mã. | `Pending UAT` |
| **FR-20, BR-10, BR-11** | `UAT-RED-01` | `PARTNER_STAFF` quét/nhập mã `AVAILABLE`, còn hạn, đúng chi nhánh áp dụng. | Tạo `VoucherUsageLog`, chuyển mã sang `USED` (với voucher dùng 1 lần). | `Pending UAT` |
| **FR-20, BR-11** | `UAT-RED-02` | Quét lại mã đã `USED`, mã đã hết hạn, mã bị `LOCKED`, hoặc quét sai chi nhánh. | Từ chối đổi mã và hiển thị lý do cụ thể; nếu quá hạn tự động cập nhật `EXPIRED`. | `Pending UAT` |
| **FR-20, BR-12** | `UAT-RED-03` | Đổi mã của chiến dịch `isMultiUse = true` với `maxUsesPerCode = 3`. | Lần 1 & 2 giữ `AVAILABLE` (ghi nhận 2 `VoucherUsageLog`); lần 3 chuyển sang `USED`; lần 4 bị từ chối. | `Pending UAT` |
| **FR-13, BR-09** | `UAT-REF-01` | Khách hàng yêu cầu hoàn tiền cho đơn đã `PAID`, mã chưa dùng, nằm trong `refundDeadlineAt` theo snapshot. | Hệ thống chấp nhận kiểm tra điều kiện theo snapshot trên `OrderItem` và tạo luồng hoàn tiền (`PaymentRefund`). | `Pending UAT` |
