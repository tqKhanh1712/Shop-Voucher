# 04. Quy trình Nghiệp vụ (`BPMN Processes`)

Thư mục này mô tả 2 quy trình nghiệp vụ cốt lõi nhất của hệ thống `Shop-Voucher`, kèm file sơ đồ `.drawio` để mở/chỉnh sửa trực tiếp trên diagrams.net:

- [purchase-process.drawio](./purchase-process.drawio) — Quy trình Mua voucher (Giỏ hàng → Giữ chỗ → Thanh toán → Phát hành mã)
- [redeem-process.drawio](./redeem-process.drawio) — Quy trình Xác minh & Đổi voucher tại chi nhánh

---

## 1. Quy trình Mua Voucher (Purchase Process)

```mermaid
flowchart TD
  Start([Customer bắt đầu Checkout]) --> OrderReq["Tạo đơn hàng (POST /orders)\n& Chọn cổng: Stripe / PayPal / ZaloPay / MoMo"]
  OrderReq --> CheckStock{"Chiến dịch APPROVED,\ntrong giờ bán & đủ tồn khả dụng?"}
  CheckStock -- Không --> ErrStock(["Từ chối đơn:\nHết số lượng / Ngừng bán"])
  CheckStock -- Có --> Reserve["Tăng reservedStock\nTạo Order PENDING + InventoryReservation (15 phút)\nLưu snapshot chính sách hoàn tiền"]
  Reserve --> InitPay["Tạo PaymentTransaction (idempotencyKey)\nChuyển hướng sang cổng thanh toán"]
  InitPay --> WaitPG{"Kết quả từ cổng thanh toán\n/ Hết hạn giữ chỗ 15 phút?"}

  WaitPG -- "Quá hạn 15 phút / Hủy / Thất bại" --> Release["Giải phóng Reservation (EXPIRED / RELEASED)\nHoàn trả reservedStock"]
  Release --> EndFail(["Đơn CANCELLED / Payment FAILED"])

  WaitPG -- "Webhook / IPN / Capture" --> VerifyWH{"Chữ ký, số tiền, tiền tệ hợp lệ\n& chưa xử lý (Idempotent)?"}
  VerifyWH -- "Trùng lặp (Đã xử lý)" --> IgnoreWH(["Bỏ qua webhook lặp,\nkhông cấp trùng mã"])
  VerifyWH -- "Sai chữ ký / sai tiền" --> LogErr(["Ghi log FAILED/IGNORED,\nkhông chốt đơn"])
  VerifyWH -- "Hợp lệ & Thành công" --> Finalize["Chốt Order CONFIRMED / PAID\nReservation COMMITTED, tăng soldQuantity"]
  Finalize --> IssueCode["Sinh bộ VoucherCode (AVAILABLE)\nGửi Email (người mua hoặc recipientEmail nếu isGift)"]
  IssueCode --> EndOK(["Hoàn tất: Mã hiển thị trong Ví Voucher"])
```

### Các tình huống ngoại lệ đã xử lý trong quy trình
1. **Hết số lượng (`available < quantity`)**: Hệ thống khóa dòng chiến dịch (`FOR UPDATE`) theo thứ tự ổn định, tính `capacity - (soldQuantity + reservedStock)`. Nếu không đủ, từ chối ngay trước khi tạo đơn để chống oversell.
2. **Thanh toán thất bại hoặc người dùng hủy**: `PaymentTransaction` chuyển sang `FAILED` / `CANCELLED`, giải phóng `InventoryReservation` và trả lại `reservedStock`.
3. **Quá hạn giữ chỗ (`15 phút`)**: Hệ thống định kỳ quét các `InventoryReservation` ở trạng thái `ACTIVE` đã quá `expiresAt`, chuyển sang `EXPIRED` và hoàn trả `reservedStock`.
4. **Webhook gửi lặp / sai chữ ký**: `PaymentWebhookEvent` kiểm tra `signatureValid` và đối soát `idempotencyKey` / `PaymentFinalizationService` để đảm bảo một đơn hàng chỉ phát hành đúng 1 bộ mã voucher.

---

## 2. Quy trình Đổi Voucher tại Chi nhánh (Redemption Process)

```mermaid
flowchart TD
  RStart([Customer xuất trình QR / Mã]) --> Scan["Partner Staff / Partner quét QR hoặc nhập mã\n(/partner/redeem)"]
  Scan --> Verify["Gọi GET /vouchers/redeem/verify/:code\nHiển thị trạng thái & điều kiện sử dụng"]
  Verify --> Confirm["Nhân viên bấm Xác nhận đổi\n(POST /vouchers/redeem)"]
  Confirm --> LockRow["Khóa dòng VoucherCode (SELECT FOR UPDATE)\nchống quét trùng đồng thời"]
  LockRow --> CheckOwner{"Đúng Partner sở hữu &\nChi nhánh thuộc CampaignBranch?"}
  CheckOwner -- Sai --> RejectBranch(["Từ chối (403/400):\nSai đối tác hoặc sai chi nhánh"])
  CheckOwner -- Đúng --> CheckStatus{"Trạng thái mã == AVAILABLE?"}
  CheckStatus -- "USED / LOCKED / CANCELLED" --> RejectUsed(["Từ chối (400):\nMã đã dùng hoặc bị khóa"])
  CheckStatus -- "EXPIRED hoặc quá hạn" --> MarkExp["Cập nhật status = EXPIRED"] --> RejectExp(["Từ chối (400): Voucher hết hạn"])
  CheckStatus -- "AVAILABLE & còn hạn" --> CheckMulti{"isMultiUse == true &\nsố lần dùng < maxUsesPerCode?"}
  CheckMulti -- "Đã hết lượt" --> RejectLimit(["Từ chối (400): Đã đạt giới hạn lượt dùng"])
  CheckMulti -- "Hợp lệ (hoặc dùng 1 lần)" --> LogUsage["Tạo VoucherUsageLog (branchId, usedAt)\nCập nhật USED (nếu hết lượt) hoặc giữ AVAILABLE"]
  LogUsage --> REndOK(["Đổi mã thành công"])
```

### Các tình huống ngoại lệ đã xử lý trong quy trình
1. **Voucher đã dùng (`USED`)**: Chặn ngay ở bước kiểm tra trạng thái; đồng thời dùng `SELECT FOR UPDATE` để chặn 2 nhân viên quét cùng 1 mã tại cùng một thời điểm.
2. **Voucher hết hạn (`EXPIRED`)**: Kiểm tra cả `expiresAt` riêng của `VoucherCode` và `usageEndTime` của `VoucherCampaign`; nếu quá hạn thì tự động cập nhật `status = EXPIRED` và từ chối.
3. **Sai chi nhánh hoặc sai đối tác**: Kiểm tra `CampaignBranch` (chiến dịch có áp dụng tại chi nhánh đó không) và `branchId` của `PARTNER_STAFF` (nhân viên chỉ được đổi tại chi nhánh mình phụ trách).
4. **Mã bị khóa hoặc đã hủy (`LOCKED` / `CANCELLED`)**: Từ chối đổi mã khi mã đang bị khóa xử lý sự cố hoặc đã hoàn tiền/hủy.
5. **Voucher dùng nhiều lần (`isMultiUse`)**: Cho phép đổi nhiều lần cho tới khi số lượng `VoucherUsageLog` chạm ngưỡng `maxUsesPerCode`, sau đó mới chuyển sang `USED`.
