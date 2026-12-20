# Prototype Phần mềm Quản lý công việc nội bộ (QLCV)

**Đơn vị:** Phòng Địa chất và Khoáng sản – Sở Công Thương tỉnh Thanh Hóa  
**Bản chạy thử trực tuyến (GitHub Pages):** https://tuanpt-hub.github.io/qlcv-phong-dcks-prototype/  
**Tài liệu Yêu cầu Sản phẩm chính thức (PRD v2.0):** [`docs/PRD_v2_QLCV_Phong_DCKS.md`](./docs/PRD_v2_QLCV_Phong_DCKS.md)  
**Tech Stack triển khai chính thức:** Next.js (App Router) + NestJS + PostgreSQL 16 + Prisma ORM + Redis/BullMQ *(100% TypeScript Monorepo)*

## Tài liệu trong Repository
- [`docs/PRD_v2_QLCV_Phong_DCKS.md`](./docs/PRD_v2_QLCV_Phong_DCKS.md) — Bản PRD v2.0 đầy đủ tổng hợp toàn bộ yêu cầu nghiệp vụ, ma trận phân quyền chống leo thang quyền theo **Quy chế làm việc tháng 12/2026**, mô hình dữ liệu PostgreSQL, kiến trúc chia 10 module và bộ test case nghiệm thu.
- [`index.html`](./index.html) — Bản Prototype tương tác nghiệm thu UI/UX (Light/Dark mode, Google Font `Be Vietnam Pro`, 100% SVG icons, responsive Mobile/Tablet/PC, Icon-Rail thu gọn).

## Tính năng chính trong Prototype
- **Chuyển đổi 6 vai trò** tuân thủ chặt Quy chế làm việc tháng 12/2026 (12 công chức, viên chức biệt phái thực tế + Lãnh đạo Sở): Trưởng phòng, Phó trưởng phòng, Phó phòng được ủy quyền TP (hiển thị thanh tím *"Đang điều hành thay Trưởng phòng"*), Tổ trưởng, Chuyên viên, Lãnh đạo Sở (chỉ xem + ghi ý kiến chỉ đạo).
- **Bảng điều hành & Danh sách nhiệm vụ toàn phòng**: 7 nút lọc trạng thái 1-click kèm 7 màu tô dòng, lọc theo chuyên viên (menu dọc thu gọn Icon-Rail) và hộp thoại Xuất Excel.
- **Chuỗi xác nhận hoàn thành 2 cấp (Điều 11)**: Chuyên viên báo cáo bằng số, ký hiệu văn bản eOffice (không tải tệp) → Tổ trưởng xác nhận → Trưởng phòng chấm chất lượng 1–5★ và đóng việc.
- **Hồ sơ TTHC (Kanban theo bước)** & **Tạm dừng đồng hồ** tự động lùi hạn (ngày làm việc cho TTHC, ngày lịch cho việc thường).
- **Nhập nhiệm vụ tự động từ eOffice (4 bước)**, **Tổ công tác** (8 chế độ xem: Theo tuần, Gantt & Mốc, Chờ Tổ trưởng duyệt, Danh sách, Kanban, Dòng hoạt động, Lịch, Thành viên), **Cập nhật nhanh 16h30** (cảnh báo 3 màu Xanh/Vàng/Đỏ), **Lịch công tác tuần đủ 7 ngày** (hạn 16h30 Thứ Sáu), **CSDL Mỏ khoáng sản dùng chung**, **Ủy quyền điều hành (Điều 5.7)**, **Báo cáo & Đánh giá cuối năm** (chỉ 3 chức danh chính thức).
- **Giao diện Sáng / Tối & Responsive toàn diện** cho Mobile, Tablet và PC (hiển thị đủ dữ liệu trên Mobile/Tablet, tự động hiện Smart Tooltip cho chữ rút gọn và Icon-Rail trên PC/Tablet).
