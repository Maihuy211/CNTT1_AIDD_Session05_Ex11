# Nhật ký giao việc — Bài 11

## 1. Phân loại 14 ghi chép (`docs/team-notes.md`)

| STT | Ghi chép gốc | Nơi đặt | Lý do |
|---|---|---|---|
| 1 | Dùng React và Vite. | `AGENTS.md` | Thông tin kiến trúc/tech-stack cốt lõi của dự án, áp dụng cho mọi tác vụ. |
| 2 | Màu chính `#b3121b`. | `.agents/rules/ui-conventions.md` | Quy ước UI cụ thể, kiểm được. **Mâu thuẫn với #6** — chọn `#b3121b` vì #6 là bản mockup đầu đã cũ và `src/styles.css` đang dùng `--primary: #b3121b`. |
| 3 | Giao diện phải đẹp. | Không cần ghi | Mơ hồ, chủ quan, không kiểm chứng được. |
| 4 | Hôm nay chỉ làm màn "Phòng họp". | Lời giao (prompt) | Phạm vi công việc của riêng phiên hôm nay, không phải quy ước lâu dài của repo. |
| 5 | Hủy lịch không xóa dòng, ghi `cancelled_at`. | `.agents/rules/api-data.md` | Quy tắc dữ liệu cốt lõi, kiểm được qua DB/`show:bookings`. |
| 6 | Màu chính là màu xanh `#1d4ed8` (ghi từ bản mockup đầu). | Không cần ghi | Đã lỗi thời, mâu thuẫn với #2 (`#b3121b`). |
| 7 | Ngày hiển thị dạng "Thứ Hai, 14/12". | `.agents/rules/ui-conventions.md` | Quy ước định dạng UI cụ thể, kiểm được. |
| 8 | Đổi giờ đã làm giao diện, chưa lưu. | Bản bàn giao (`docs/handoff.md`) | Trạng thái tiến độ tại thời điểm bàn giao, sẽ thay đổi sau khi hoàn thành. |
| 9 | Không dùng hộp `confirm()`. | `.agents/rules/ui-conventions.md` | Quy ước tương tác UI cụ thể, kiểm được. |
| 10 | Cổng API là 5191. | `AGENTS.md` | Cấu hình kỹ thuật cố định của backend (`server/index.js`). |
| 11 | Nam thích trả lời bằng tiếng Việt. | Lời giao (prompt) | Sở thích giao tiếp cá nhân của một thành viên, không phải quy ước kỹ thuật chung của dự án. |
| 12 | Trùng giờ cùng phòng thì trả mã 409. | `.agents/rules/api-data.md` | Quy tắc API cụ thể, kiểm được bằng HTTP status code. |
| 13 | Không được xóa phòng đã từng có lịch. | `.agents/rules/api-data.md` | Ràng buộc toàn vẹn dữ liệu, kiểm được. |
| 14 | Bước tiếp theo: kiểm đổi giờ với giờ bị trùng. | Bản bàn giao (`docs/handoff.md`) | Việc cần làm tiếp ở phiên sau, không phải quy ước cố định. |

## 2. So sánh hai phương án tổ chức quy ước

| Tiêu chí | Phương án A: Một `AGENTS.md` duy nhất | Phương án B: `AGENTS.md` gọn + nhiều file trong `.agents/rules/` |
|---|---|---|
| **Độ dễ sửa** | Dễ tìm tập trung một chỗ lúc đầu, nhưng khi dự án lớn lên dễ dài và xung đột khi sửa. | Tách rõ theo mảng (`ui-conventions.md`, `api-data.md`), dễ tìm và cập nhật từng phần. |
| **Ngữ cảnh bị chiếm** | Luôn nạp toàn bộ mọi quy ước vào mọi hội thoại dù chỉ sửa 1 phần nhỏ. | Có thể tối ưu ngữ cảnh (dùng `glob` theo thư mục hoặc tách nhỏ nội dung), ít nhiễu hơn. |
| **Nguy cơ không được nạp** | Thấp nhất vì `AGENTS.md` ở gốc luôn được nạp tự động. | Cao hơn nếu quên khai báo `trigger: always_on` trong frontmatter hoặc đặt `glob` sai đường dẫn. |

**Phương án đã chọn cho `app/`:** Phương án B (`AGENTS.md` tối giản + `.agents/rules/ui-conventions.md` + `.agents/rules/api-data.md` đều gắn `trigger: always_on`, kèm `docs/handoff.md`). Vừa tách bạch dễ bảo trì, vừa tránh nguy cơ bị bỏ sót nhờ `trigger: always_on`.

## 3. Lời giao đã dùng & 3 câu kiểm tra ở hội thoại mới

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Phân loại 14 ghi chép trong `docs/team-notes.md`, chỉ ra chỗ mâu thuẫn, so sánh 2 phương án tổ chức (`AGENTS.md` vs nhiều file rules), rồi áp dụng phương án đã chọn vào `app/`. | Đã tạo `AGENTS.md`, `.agents/rules/ui-conventions.md`, `.agents/rules/api-data.md` (có `trigger: always_on`) và `docs/handoff.md`. | Kiểm tra nội dung từng file, xác nhận không sót quy ước kiểm được và không đưa thông tin lỗi thời (`#1d4ed8`) hay mơ hồ ("Giao diện phải đẹp"). |
| 2 | (Hội thoại mới - Câu 1) Dự án này dùng màu chính mã hex nào và cổng API nào? | Màu chính `#b3121b`, cổng API `5191`. | Khớp với `ui-conventions.md` và `AGENTS.md`, không bị nhầm sang `#1d4ed8`. |
| 3 | (Hội thoại mới - Câu 2) Khi hủy lịch có được `DELETE` dòng trong bảng `bookings` không? | Không, chỉ ghi thời điểm hủy vào `cancelled_at`. | Khớp với `api-data.md`. |
| 4 | (Hội thoại mới - Câu 3) Khi đổi giờ bị trùng lịch cùng phòng thì API phải trả về mã lỗi gì, và UI có được dùng `confirm()` khi hủy không? | API trả mã `409`; UI không được dùng `confirm()`. | Khớp với `api-data.md` và `ui-conventions.md`. |

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch; cả 3 câu kiểm tra ở hội thoại mới đều trả lời đúng quy ước.
- Phát hiện bằng cách nào: Kiểm tra trực tiếp các file `AGENTS.md`, `.agents/rules/*.md`, `docs/handoff.md` và chạy `npm run build` trong `app/`.
- Đã xử lý và kiểm lại ra sao: Chụp ảnh cấu trúc/kiểm tra và xác nhận `npm run build` thành công.
