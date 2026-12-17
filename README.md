# Shop-Voucher

Nền tảng thương mại điện tử e-voucher đa đối tác (Multi-partner E-Voucher Marketplace), kết nối **Khách hàng (`CUSTOMER`)**, **Đối tác (`PARTNER`)**, **Nhân viên chi nhánh (`PARTNER_STAFF`)** và **Quản trị viên (`ADMIN`)** với quy trình khép kín từ phát hành chiến dịch, tìm kiếm thông minh, giữ chỗ tồn kho, thanh toán đa cổng (**Stripe, PayPal, ZaloPay, MoMo**) đến xác minh & đổi mã tại điểm bán.

- **Live Demo**: `[TODO: Thêm link demo tại đây]`
- **Figma Wireframes**: `[TODO: Thêm link Figma tại đây]`

---

## 1. Sơ đồ Tổng quan Hệ thống

```mermaid
flowchart LR
  Web["Web App (Next.js 16 / React 19\nnext-intl vi/en, QR Scan)"]
  API["Backend API (NestJS 11\nPrisma 7, REST, Auth/RBAC)"]
  DB[("PostgreSQL + pgvector\n28 Models")]
  PG["Payment Gateways\nStripe | PayPal | ZaloPay | MoMo"]
  Mail["Email Service\n(Nodemailer)"]

  Web <-->|HTTPS / JSON| API
  API <--> DB
  API <-->|Checkout & Webhook/IPN| PG
  API -->|OTP, Reset Password, Voucher Code| Mail
```

---

## 2. Công nghệ sử dụng

- **Backend (`apps/api`)**: NestJS 11, Prisma 7, PostgreSQL (`pgvector`, `tsvector`), Passport JWT, `@nestjs/throttler`, Nodemailer, Jest & Supertest.
- **Frontend (`apps/web`)**: Next.js 16, React 19, Tailwind CSS v4, `next-intl` (`vi`/`en`), `qrcode.react`, `html5-qrcode`, Vitest.
- **Cổng thanh toán tích hợp**: **Stripe**, **PayPal**, **ZaloPay**, **MoMo**.

---

## 3. Bộ tài liệu Phân tích Nghiệp vụ (`docs/ba/`)

> **Lưu ý ngữ cảnh**: Bộ tài liệu BA dưới đây được **chuẩn hóa và hệ thống hóa lại sau giai đoạn phát triển** (*post-development BA standardization*), đối chiếu trực tiếp với mã nguồn thực tế (`apps/api`, `apps/web`, `schema.prisma`).

| STT | Tài liệu | Nội dung chính |
| :--- | :--- | :--- |
| 1 | [01-overview.md](./docs/ba/01-overview.md) | Bối cảnh, mục tiêu, 4 nhóm stakeholder + 4 cổng thanh toán, phạm vi Trong/Ngoài. |
| 2 | [02-requirements.md](./docs/ba/02-requirements.md) | Bảng yêu cầu chức năng (`FR-01`..`FR-28`) theo MoSCoW và yêu cầu phi chức năng (`NFR-01`..`NFR-08`). |
| 3 | [03-use-cases.md](./docs/ba/03-use-cases.md) | Sơ đồ tổng ([use-case-overview.drawio](./docs/ba/diagrams/use-case-overview.drawio)) và đặc tả 5 Use Case chính. |
| 4 | [04-processes/README.md](./docs/ba/04-processes/README.md) | 2 sơ đồ BPMN: [Luồng mua voucher](./docs/ba/04-processes/purchase-process.drawio) & [Luồng đổi voucher](./docs/ba/04-processes/redeem-process.drawio). |
| 5 | [05-user-stories.md](./docs/ba/05-user-stories.md) | 12 Business Rules (`BR-01`..`BR-12`) và User Stories kèm Acceptance Criteria (`Given-When-Then`). |
| 6 | [06-data-and-ui.md](./docs/ba/06-data-and-ui.md) | ERD chia theo 5 cụm (28 models), Data Dictionary các bảng cốt lõi và danh sách màn hình Wireframe. |
| 7 | [07-uat.md](./docs/ba/07-uat.md) | Ma trận truy vết yêu cầu kiểm thử UAT (`FR/BR` → `Test Case` → `Expected` → `Actual`). |

Tài liệu kiểm thử tự động hiện có: [testing/TEST_AUTOMATION_GUIDE.md](./testing/TEST_AUTOMATION_GUIDE.md).

---

## 4. Thông tin Nhóm & Đóng góp Cá nhân

- **Quy mô nhóm**: 4 thành viên.
- **Phần việc cá nhân đảm nhận**:
  - `[TODO: Liệt kê các phân hệ/chức năng bạn trực tiếp thiết kế & code, ví dụ: Auth, Order/InventoryReservation, Payment Gateways (Stripe/PayPal/ZaloPay/MoMo), hoặc Frontend...]`
  - Chuẩn hóa toàn bộ bộ tài liệu BA (`docs/ba/`) từ mã nguồn hoàn thiện để phục vụ quản lý yêu cầu, kiểm thử UAT và hồ sơ nghề nghiệp.
