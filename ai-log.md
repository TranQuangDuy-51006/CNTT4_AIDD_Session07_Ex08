# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | “Create ex08/app/docs/plans/equipment-request.md for the copied starter-booking-app. First copy starter-booking-app to ex08/app, then copy ex08/docs/specs/equipment-request.md into ex08/app/docs/specs/equipment-request.md. Inspect the source app and the spec. Plan work in the required order: data, API, then screens. Each task needs a concise implementation scope and a verifiable 'Cách kiểm'. Do not implement any product code. Stop after creating the plan and report the task sequence. Avoid overwriting unrelated files.” | Agent tạo bản sao app, chép spec và lập plan dữ liệu → API → màn hình, có cách kiểm cho từng task. | Đọc plan và spec, rồi sửa plan trước khi cho viết code: task dữ liệu dùng bảng liên kết `booking_equipment`; chuyển nội dung bảo toàn thiết bị khi đổi giờ thành task API sau task nhận/kiểm tra/trả thiết bị. Spec giữ nguyên. |
| 2 | “Work only on Ex08 plan task 1.1 in ex08/app: add the normalized SQLite `booking_equipment` relation with one row per valid equipment item per booking, using a safe idempotent schema initialization/migration that preserves existing records. Do not edit the spec or plan, do not implement API/UI, and do not commit. Run the task's stated DB/data checks and report exact outcomes plus changed files. Stop after task 1.1; the user must verify it before any later task starts.” | Agent thêm bảng liên kết, khóa ngoại và kiểm tra ràng buộc; báo đã kiểm migration với DB cũ. | Trước task 2.1, chép DB baseline từ starter vào bản sao, chạy khởi tạo schema rồi kiểm tra ba lịch cũ vẫn nguyên, bảng mới tồn tại và có 0 thiết bị. Task 1.1 đạt rồi mới giao task kế tiếp. |
| 3 | “Task 1.1 self-check is complete and passed: I copied the untouched starter DB into ex08/app/server/data.db, ran the updated db.js initialization, and confirmed the three existing bookings remained, the relation exists, and it has zero rows. Proceed with only plan task 2.1: update the API to accept an optional `equipment` list on POST (default []), reject any non-array or out-of-allowlist item with HTTP 400 before creating a booking, insert booking and relation rows atomically, and include equipment in GET booking payloads in canonical order Máy chiếu, Micro, Bảng trắng. Do not edit plan/spec or UI and do not implement reschedule task 2.2. Run the focused API checks against this preserved ex08/app/server/data.db, report exact results/files, then stop.” | Agent chỉ sửa API, báo POST/GET, thứ tự chuẩn, từ chối giá trị sai và rollback khi lưu thiết bị lỗi; API check trên cổng tạm 5192 vì 5191 đang bận. | Tự gọi API cục bộ: POST Micro + Máy chiếu trả 201; GET trả `["Máy chiếu","Micro"]`; POST không có equipment trả 201 và GET trả `[]`; POST `Tivi` trả 400, không tạo lịch và số lịch không tăng. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Biểu diễn dữ liệu thiết bị | Bảng liên kết riêng `booking_equipment` | Một lịch có 0–3 loại thiết bị; bảng cho phép khóa ngoại, ràng buộc danh mục và không phải sửa nội dung các lịch cũ. |
| Thứ tự hai task đầu | Task 1.1 dữ liệu, sau đó task 2.1 API | Đúng yêu cầu kiểm từng task trước khi làm task sau và đúng thứ tự dữ liệu → API → màn hình. |
| Phạm vi hoàn thành | Chỉ task 1.1 và 2.1; chưa làm đổi giờ hoặc màn hình thiết bị | Đề yêu cầu hai task đầu; task 2.2 và nhóm task màn hình còn lại trong plan. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Bản plan ban đầu đặt “giữ thiết bị khi đổi giờ” thành task dữ liệu 1.2 và có phần việc chồng với task đổi giờ trong API, làm hai task đầu chưa rõ là dữ liệu rồi API.
- Phát hiện bằng cách nào: Đọc toàn bộ plan trước khi cấp quyền viết code và so thứ tự với yêu cầu dữ liệu → API → màn hình.
- Đã xử lý và kiểm lại ra sao: Tôi sửa plan trước khi giao task 1.1: chỉ giữ lưu trữ ở nhóm dữ liệu; chuyển bảo toàn thiết bị khi đổi giờ xuống sau task nhận/kiểm tra/trả thiết bị trong nhóm API. Sau đó kiểm task 1.1 đạt mới giao task 2.1. Không đổi spec.

## 4. Bảng tự kiểm

| Task | Cách kiểm | Bạn đã làm gì | Thấy gì | Đạt? |
|---|---|---|---|---|
| 1.1 — Dữ liệu | Migration giữ nguyên lịch cũ; bảng liên kết tồn tại và ban đầu rỗng | Chép DB baseline, khởi tạo schema, chạy `npm run show:bookings` và truy vấn SQLite | Ba lịch cũ giữ nguyên; `booking_equipment` có 0 dòng | Có |
| 2.1 — API | POST/GET theo thứ tự chuẩn; từ chối thiết bị ngoài danh mục và không tạo lịch | Gọi POST/GET từ trình duyệt vào API cục bộ, rồi xem DB | Micro + Máy chiếu trả theo thứ tự Máy chiếu, Micro; không chọn trả `[]`; `Tivi` trả 400 và không tăng số lịch | Có |
| Ba màn hình cũ | Phòng họp, Đặt phòng, Lịch của tôi vẫn mở và có dữ liệu | Mở từng tab trong trình duyệt sau khi phục hồi DB baseline | Danh sách phòng, form đặt và hai lịch của Nam đều hiển thị | Có |
| DB sau kiểm thử | Dữ liệu cũ không bị thay đổi bởi dữ liệu thử | Phục hồi DB baseline sau API test, chạy `npm run show:bookings` | Còn đúng 3 lịch gốc; bảng thiết bị rỗng | Có |

## 5. Kiểm tra build

- `npm run build`: đạt.
- `node --check server/index.js` và `node --check server/db.js`: đạt.
