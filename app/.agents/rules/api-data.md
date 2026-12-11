---
trigger: always_on
---

# Quy ước dữ liệu & API

- Hủy lịch không xóa dòng trong bảng `bookings`, chỉ ghi thời điểm hủy vào cột `cancelled_at`.
- Đặt hoặc đổi lịch trùng giờ cùng phòng (với lịch chưa hủy) phải trả về HTTP `409`.
- Không được xóa phòng đã từng có lịch đặt.
