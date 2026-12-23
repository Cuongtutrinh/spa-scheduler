# Spa Scheduler

Ứng dụng web xếp ca làm việc theo tuần cho nhân viên spa. Nhân viên được ghép nhóm và xoay vòng tự động theo tuần, quản lý có thể chỉnh lại nhóm bằng tay.

## Tính năng

- Quản lý danh sách nhân viên.
- Tự động ghép cặp và xoay vòng (round-robin) theo số tuần, hỗ trợ số nhân viên lẻ.
- Chỉnh nhóm thủ công cho từng tuần.
- Xem lịch các tuần trước và sau.
- Chế độ chụp màn hình với bảng gọn cho điện thoại.
- Dữ liệu lưu trên trình duyệt bằng `localStorage`, không cần backend.

## Công nghệ

React 18, Vite 5, Tailwind CSS 3. Cấu hình deploy cho Vercel nằm trong `vercel.json`.

## Chạy dự án

```bash
git clone https://github.com/Cuongtutrinh/spa-scheduler.git
cd spa-scheduler
npm install
npm run dev
```

Build production: `npm run build`, kết quả nằm trong `dist/`.

## Cấu trúc

| File | Vai trò |
|---|---|
| `App.jsx` | Giao diện và logic xếp lịch |
| `main.jsx` | Điểm khởi chạy React |
| `styles.css` | Tailwind và style chung |
