# Kế hoạch: Ghi thiết bị cần chuẩn bị

## Thứ tự thực hiện

1. Dữ liệu
2. API
3. Màn hình

## 1. Dữ liệu

### Tác vụ 1.1 — Lưu thiết bị gắn với lịch đặt
- **Phạm vi triển khai:** Tạo bảng liên kết `booking_equipment` để lưu từng thiết bị hợp lệ theo lịch; migration tạo bảng an toàn trên DB hiện có, không sửa hay xóa các lịch cũ.
- **Cách kiểm:** Chạy khởi tạo DB; xác nhận bảng liên kết tồn tại, số lịch cũ không đổi, các lịch cũ đọc được và chưa có thiết bị gắn vào.

## 2. API

### Tác vụ 2.1 — Nhận, kiểm tra và trả thiết bị
- **Phạm vi triển khai:** Bổ sung trường thiết bị cho payload tạo lịch và dữ liệu booking trả về; chỉ chấp nhận `Máy chiếu`, `Micro`, `Bảng trắng`, lưu và trả theo đúng thứ tự này; mặc định là danh sách rỗng nếu không chọn. Tạo lịch và lưu thiết bị phải cùng thành công hoặc cùng thất bại.
- **Cách kiểm:** Gọi `POST /api/bookings` với Micro và Máy chiếu rồi `GET /api/bookings?owner=Nam`, xác nhận thứ tự là Máy chiếu, Micro; gọi POST với `Tivi`, xác nhận máy chủ trả `400` và không thêm lịch.

### Tác vụ 2.2 — Bảo toàn thiết bị khi đổi giờ
- **Phạm vi triển khai:** Cập nhật API đổi giờ để bản ghi mới giữ thiết bị của bản ghi cũ trong cùng giao dịch; không cho sửa thiết bị riêng qua API đổi giờ.
- **Cách kiểm:** Đổi giờ một lịch đã có Micro và Máy chiếu; phản hồi và truy vấn lại lịch mới đều vẫn gồm đủ hai thiết bị.

## 3. Màn hình

### Tác vụ 3.1 — Thêm ba ô đánh dấu vào form đặt phòng
- **Phạm vi triển khai:** Trong `BookingForm`, thêm ba checkbox cho Máy chiếu, Micro, Bảng trắng; mặc định không chọn; gửi danh sách thiết bị cùng payload đặt phòng.
- **Cách kiểm:** Mở form, xác nhận ba checkbox đều trống mặc định; chọn Micro và Máy chiếu rồi đặt phòng, lịch mới được tạo với hai thiết bị.

### Tác vụ 3.2 — Hiện thiết bị trên thẻ “Lịch của tôi”
- **Phạm vi triển khai:** Trong thẻ booking của `MyBookings`, hiện dòng `Cần: ...` theo thứ tự Máy chiếu, Micro, Bảng trắng; không có dòng này khi danh sách rỗng.
- **Cách kiểm:** Đặt một lịch có Micro + Máy chiếu và một lịch không chọn gì; thẻ đầu hiện `Cần: Máy chiếu, Micro`, thẻ sau không có dòng `Cần`.

### Tác vụ 3.3 — Xác nhận thiết bị không đổi sau khi đổi giờ
- **Phạm vi triển khai:** Giữ nguyên giao diện danh sách thiết bị khi đổi giờ; không thêm ô sửa thiết bị vào form đổi giờ; dữ liệu booking mới hiển thị đúng thiết bị cũ sau khi lưu giờ.
- **Cách kiểm:** Đổi giờ lịch có hai thiết bị, đóng/mở lại thẻ hoặc tải lại trang; thẻ vẫn hiện đủ `Cần: Máy chiếu, Micro`.
