# 01. Bối cảnh và Phạm vi Dự án (`Shop-Voucher`)

> **Ghi chú tài liệu**: Tài liệu này được chuẩn hóa theo góc nhìn Business Analyst (BA) sau khi hệ thống `Shop-Voucher` đã hoàn thiện phát triển. Mọi đối tượng, vai trò, cổng thanh toán và phạm vi đều đối chiếu trực tiếp từ mã nguồn thực tế (`apps/api`, `apps/web`, `apps/api/prisma/schema.prisma`).

---

## 1. Bối cảnh & Vấn đề cần giải quyết

Thị trường mua bán và sử dụng e-voucher (phiếu ưu đãi điện tử) thường gặp 4 vấn đề nghiệp vụ cốt lõi khi vận hành đa đối tác:

1. **Bán quá số lượng tồn (Overselling)**: Khi nhiều khách hàng cùng thanh toán một chiến dịch voucher có giới hạn số lượng (`capacity`), nếu không có cơ chế giữ chỗ tạm thời trong lúc chờ cổng thanh toán phản hồi, hệ thống dễ phát hành vượt số lượng cho phép.
2. **Đứt gãy giữa mua trực tuyến và đổi mã tại điểm bán**: Khách hàng mua voucher online nhưng nhân viên tại cửa hàng/chi nhánh gặp khó khăn khi xác minh mã hợp lệ, kiểm tra đúng chi nhánh áp dụng, hạn sử dụng, hoặc ngăn chặn việc sử dụng lại mã đã dùng.
3. **Thiếu minh bạch trong hoàn tiền và khiếu nại**: Chính sách hoàn tiền/hủy của chiến dịch có thể thay đổi theo thời gian, dẫn đến tranh chấp nếu không lưu vết chính sách tại thời điểm khách hàng đặt mua.
4. **Phân mảnh kênh thanh toán & tìm kiếm**: Khách hàng cần thanh toán linh hoạt qua nhiều cổng nội địa và quốc tế, đồng thời dễ dàng tìm được ưu đãi phù hợp theo nhu cầu, danh mục hoặc khu vực (tỉnh/thành phố).

---

## 2. Mục tiêu của hệ thống

- Xây dựng nền tảng thương mại điện tử e-voucher đa đối tác (multi-partner), kết nối **Đối tác bán voucher**, **Nhân viên chi nhánh**, **Khách hàng** và **Quản trị viên**.
- Đảm bảo **toàn vẹn tồn kho và giao dịch**: giữ chỗ tồn kho có thời hạn (`InventoryReservation`) khi tạo đơn và xử lý thanh toán idempotent qua webhook/IPN.
- Số hóa quy trình **phát hành và đổi mã voucher** bằng mã định danh duy nhất / QR Code, kiểm soát chặt chẽ phạm vi chi nhánh và số lần sử dụng (`isMultiUse`, `maxUsesPerCode`).
- Chuẩn hóa quy trình **hậu mãi**: đánh giá chiến dịch, hoàn tiền theo chính sách lưu vết tại thời điểm mua (`OrderItem` snapshot), và xử lý khiếu nại đa bên có theo dõi hạn xử lý.

---

## 3. Các bên liên quan (Stakeholders)

| Nhóm Stakeholder | Vai trò trong hệ thống (`UserRole` / Hệ thống ngoài) | Mục tiêu & Trách nhiệm chính |
| :--- | :--- | :--- |
| **Khách hàng (Customer)** | `CUSTOMER` | Tìm kiếm, xem chi tiết voucher; quản lý giỏ hàng; đặt đơn và thanh toán; lưu trữ & sử dụng mã trong ví voucher (hoặc gửi tặng qua email); đánh giá chiến dịch; yêu cầu hoàn tiền và gửi khiếu nại. |
| **Đối tác / Cửa hàng (Partner)** | `PARTNER` | Đăng ký hồ sơ doanh nghiệp (chờ Admin duyệt); quản lý chi nhánh và tài khoản nhân viên; tạo, chỉnh sửa và gửi duyệt chiến dịch voucher; theo dõi mã đã phát hành và phản hồi khiếu nại liên quan. |
| **Nhân viên chi nhánh (Partner Staff)** | `PARTNER_STAFF` | Xác minh (`verify`) và thực hiện đổi mã voucher (`redeem`) cho khách hàng trực tiếp tại chi nhánh được phân công. |
| **Quản trị viên (Admin)** | `ADMIN` | Phê duyệt/từ chối hồ sơ đối tác và chiến dịch voucher; quản lý danh mục, người dùng, đơn hàng/hoàn tiền; điều phối & xử lý khiếu nại; quản trị nội dung (banner, bài viết, popup, chính sách) và tra cứu nhật ký kiểm toán (`AuditLog`, `ActivityLog`). |
| **Cổng thanh toán (Payment Gateways)** | Hệ thống ngoài: **Stripe**, **PayPal**, **ZaloPay**, **MoMo** | Xử lý thanh toán trực tuyến, trả về kết quả qua redirect/capture và gửi thông báo trạng thái bất đồng bộ qua Webhook/IPN để hệ thống đối soát và phát hành mã voucher. |
| **Dịch vụ Email (SMTP/Mail)** | Hệ thống ngoài (`Nodemailer`) | Gửi mã xác thực tài khoản, liên kết đặt lại mật khẩu, và email phát hành mã voucher (cho người mua hoặc người nhận quà tặng). |

---

## 4. Phạm vi dự án (Scope)

### 4.1. Trong phạm vi (In-Scope)

Các phân hệ đã được xây dựng trong mã nguồn và thuộc phạm vi chuẩn hóa tài liệu BA:

| Phân hệ | Chức năng chính | Mức độ đặc tả trong bộ tài liệu BA |
| :--- | :--- | :--- |
| **1. Tài khoản & Xác thực** | Đăng ký, xác thực tài khoản, đăng nhập/đăng xuất, làm mới phiên, quên/đặt lại mật khẩu, quản lý hồ sơ cá nhân, phân quyền 4 vai trò. | Có trong `FR`, đặc tả chi tiết Use Case Đăng ký (`03-use-cases.md`). |
| **2. Danh mục & Tìm kiếm** | Hiển thị danh sách voucher công khai, lọc theo danh mục/tỉnh thành/đối tác, tìm kiếm kết hợp từ khóa + từ đồng nghĩa (`SearchSynonym`) + ngữ nghĩa, ghi nhận lượt tìm & click (`SearchLog`). | Có trong `FR`, đặc tả chi tiết Use Case Tìm kiếm (`03-use-cases.md`). |
| **3. Giỏ hàng, Đơn hàng & Giữ chỗ** | Thêm/sửa/xóa giỏ hàng (`CartItem`), tạo đơn hàng (`Order`), giữ chỗ tồn kho tạm thời (`InventoryReservation`), mua tặng (`isGift`, `recipientEmail`), yêu cầu hoàn tiền (`PaymentRefund`). | Có trong `FR`, đặc tả chi tiết Use Case Mua & BPMN Luồng mua. |
| **4. Thanh toán đa cổng** | Tạo phiên thanh toán qua **Stripe, PayPal, ZaloPay, MoMo** (kèm chế độ mock-success phục vụ kiểm thử), xử lý Webhook/IPN & Capture, chống ghi nhận trùng giao dịch. | Có trong `FR`, đặc tả chi tiết Use Case Mua, BPMN & Business Rules. |
| **5. Chiến dịch & Đổi mã Voucher** | Tạo/sửa/gửi duyệt/tạm dừng chiến dịch (`VoucherCampaign`), ví voucher khách hàng (`VoucherCode`), xác minh & đổi mã tại chi nhánh (`VoucherUsageLog`), khóa/mở khóa mã. | Có trong `FR`, đặc tả chi tiết Use Case Tạo voucher, Đổi voucher & BPMN Luồng đổi. |
| **6. Đối tác, Chi nhánh & Nhân viên** | Quản lý hồ sơ đối tác, phê duyệt đối tác, CRUD chi nhánh (`Branch`) và nhân viên (`PARTNER_STAFF`), dashboard thống kê đối tác/admin. | Có trong `FR` và Data Dictionary. |
| **7. Đánh giá & Khiếu nại** | Đánh giá chiến dịch (`VoucherReview`), tạo và trao đổi khiếu nại đa bên (`Complaint`, `ComplaintMessage`, `ComplaintEvent`) có mức độ ưu tiên và hạn xử lý. | Có trong `FR` (mức tổng quan), không vẽ BPMN/Use Case chi tiết riêng. |
| **8. Quản trị nội dung & Nhật ký** | Quản lý banner/bài viết/popup/chính sách (`ContentEntry`), danh mục (`VoucherCategory`), nhật ký thao tác Admin (`AuditLog`) và nhật ký hoạt động (`ActivityLog`). | Có trong `FR` (mức tổng quan), không vẽ BPMN/Use Case chi tiết riêng. |

### 4.2. Ngoài phạm vi (Out-of-Scope)

Các hạng mục sau **không nằm trong phạm vi** vận hành của hệ thống hiện tại hoặc không thuộc phạm vi đặc tả nghiệp vụ người dùng cuối:

- **Cổng thanh toán VNPay**: Không được tích hợp trong phiên bản hiện tại (chỉ hỗ trợ Stripe, PayPal, ZaloPay, MoMo).
- **Đối soát tài chính / Rút tiền tự động cho Partner (Payout/Settlement)**: Hệ thống chưa có phân hệ tính hoa hồng và chuyển khoản định kỳ tự động cho đối tác.
- **Tích điểm thành viên / Chương trình Loyalty & Mã giảm giá chồng tầng (Promo Code)**: Giá bán chỉ áp dụng trực tiếp `originalPrice` → `salePrice` trên từng chiến dịch.
- **Ứng dụng di động Native (iOS/Android)**: Hệ thống hoạt động dưới dạng Web App responsive (`Next.js`), hỗ trợ quét QR qua trình duyệt (`html5-qrcode`).
- **Công cụ CLI Import Catalog nội bộ (`catalog-import`)**: Script crawl/import dữ liệu mẫu từ nguồn ngoài (Giftpop) chỉ phục vụ nạp dữ liệu thử nghiệm, không phải luồng nghiệp vụ vận hành của người dùng.
