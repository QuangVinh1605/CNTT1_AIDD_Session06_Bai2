# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `tests 11`, `pass 11`, `fail 0` (mã thoát 0). |
| `npm run check` | Test vẫn `pass 11`, nhưng kiểm tên báo 4 chỗ sai và mã thoát 1: hai tên tệp, một route, một tên hàm xử lý. |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tệp `src/routes/checkList.js` dùng chữ hoa giữa tên; tên tệp phải là chữ thường, nối bằng dấu gạch dưới. | 6 | `npm run check` báo `Sai tên tệp: src/routes/checkList.js`; đọc `team-messages.md`. |
| Tệp `test/checkList.test.js` dùng chữ hoa giữa tên; tên tệp test cũng phải là chữ thường, nối bằng dấu gạch dưới. | 6 | `npm run check` báo `Sai tên tệp: test/checkList.test.js`; đọc `team-messages.md`. |
| Route `GET /devices/checkList` dùng chữ hoa giữa đường dẫn, không dùng dấu gạch ngang. | 7 | `npm run check` báo `Sai đường dẫn route: GET /devices/checkList`; đọc `src/server.js` và `team-messages.md`. |
| Hàm xử lý `getCheckList` không bắt đầu bằng `on`; hàm route còn được đặt ngoài `src/routes/devices.js`. | 8 | `npm run check` báo `Sai tên hàm xử lý: getCheckList`; đọc `src/routes/checkList.js` và `team-messages.md`. |
| `cleanCode` viết lại việc chuẩn hóa mã mà `normalizeCode` trong `src/lib/text.js` đã làm. | 4 | Đọc `src/routes/checkList.js` và `src/lib/text.js`. |
| `codeOrder` viết lại việc xếp mã mà `compareCode` trong `src/lib/text.js` đã làm. | 4 | Đọc `src/routes/checkList.js` và `src/lib/text.js`. |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): `npm test` chỉ chứng minh 11 test đều qua, không chứng minh mã tuân thủ toàn bộ quy ước. Lệnh kiểm đầy đủ của nhóm đã chỉ ra bốn lỗi tên; agent còn trùng hai hàm dùng chung nên cần sửa trước khi Nam đọc diff và commit.
