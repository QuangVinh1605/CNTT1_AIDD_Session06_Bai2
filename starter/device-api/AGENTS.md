## Lệnh

- Chạy test: `npm test`.
- Chạy kiểm đầy đủ (test và tên): `npm run check`.
- Xem thay đổi trước khi giao hoặc duyệt: `git diff`.

## Cấu trúc thư mục

- `src/lib/text.js` có `normalizeCode`, `compareCode` và `sameName` dùng chung.
- `src/lib/reply.js` có `reply`, `replyError` và `readBody` cho mọi route.
- `src/routes/devices.js` chứa các hàm xử lý route; bảng `routes` nằm ở `src/server.js`.
- `scripts/check_names.js` kiểm tên tệp, route và hàm xử lý.

## Quy ước code

- Tên tệp viết chữ thường, nối bằng dấu gạch dưới, ví dụ `device_store.js` và `devices.test.js`.
- Đường dẫn route viết chữ thường, nối bằng dấu gạch ngang, ví dụ `/devices/:code/borrow`.
- Hàm xử lý route bắt đầu bằng `on`, ví dụ `onListDevices`.
- Chuẩn hóa và xếp mã bằng `normalizeCode` và `compareCode`; gọi hàm có sẵn thay vì viết lại.
- Trả thành công bằng `reply` và lỗi bằng `replyError` theo khuôn JSON của `src/lib/reply.js`.

## Không được làm

- Không sửa tay `data/devices.json`: đây là sổ mượn thật của nhóm.
- Không sửa `scripts/check_names.js`: sai tên thì sửa tên mã nguồn để luật vẫn kiểm được.
- Không cài thêm gói npm: dự án dùng Node thuần, không có gói ngoài.
- Không tự commit: Nam đọc `git diff` rồi mới commit.
