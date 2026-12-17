# Bài tập 1: Đọc hiện trạng của GET /tasks và lời người yêu cầu

Họ tên: Hoàng Thiên Sơn
Lớp: HN-K24-CNTT3

Mức AI: AI-0 (không dùng agent hay công cụ AI). Điền vào chỗ `...`, giữ nguyên các bảng và nhãn.

## Phần A. GET /tasks hôm nay làm gì

Mở terminal trong thư mục `todo-api` của bài này (Git Bash hoặc terminal trong Antigravity), chạy từng lệnh. Cột 2 ghi mã HTTP. Cột 3 ghi các việc trả về theo dạng `#1, #2, #3` (đủ số, theo thứ tự in ra), hoặc mã lỗi (ví dụ `INVALID_JSON`) nếu HTTP là 4xx.

| Lệnh | Mã HTTP | Các việc trả về hoặc mã lỗi |
|---|---|---|
| `node scripts/try-request.js GET /tasks` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=false"` | 200 | #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=maybe"` | 400 | INVALID_QUERY |
| `node scripts/try-request.js GET "/tasks?q=dang nhap"` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?assignee=3"` | 200 | #1, #2, #3, #4, #5, #6 |

- A6. Hai lệnh cuối cho thấy server hôm nay làm gì với tham số nó không biết (một câu): Khi nhận tham số query mà server không biết (như `q` hoặc `assignee`), server hiện tại bỏ qua lặng lẽ không báo lỗi và trả về HTTP 200 kèm toàn bộ danh sách việc như gọi `GET /tasks`.

## Phần B. Dữ liệu thật

Mở `todo-api/data/tasks.json`. Ghi số việc theo dạng `#1, #2`.

- B1. Việc có tên chứa "đăng nhập": #1, #5
- B2. Việc chưa có hạn (`due_date` là `null`): #4
- B3. Việc của người phụ trách số 3 (`assignee_id` là 3): #1, #5

## Phần C. Lời người yêu cầu thuộc phần nào

Đọc `requester-notes.md`. Mỗi dòng dưới là một lời đã rút gọn. Cột "Thuộc phần" ghi đúng **một** trong bảy chữ: Ô tìm, Bộ lọc, Lỗi, Dạng phản hồi, Ngoài phạm vi, Cách làm, Không liên quan. Cột cuối viết một câu: lời này sẽ thành gì trong spec (một tiêu chí kiểm điều gì, một dòng Ngoài phạm vi, hay bỏ qua vì sao).

| Số | Lời (rút gọn) | Ai nói | Thuộc phần | Thành gì trong spec |
|---|---|---|---|---|
| 1 | Gõ một phần tên việc là phải ra | Hà | Ô tìm | Thành tiêu chí của ô tìm kiểm tra so khớp chuỗi con trên trường `title` (ví dụ tìm `đăng nhập` trả `#1, #5`). |
| 2 | Hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách | Hà | Ô tìm | Thành tiêu chí chuẩn hóa từ khóa tìm kiếm: bỏ dấu tiếng Việt, không phân biệt hoa thường, bỏ khoảng trắng thừa đầu/cuối và gộp nhiều khoảng trắng liên tiếp giữa các từ. |
| 3 | Ô tìm chỉ tìm trong tên việc; tìm theo tên người phụ trách để lần sau | Chị Linh | Ngoài phạm vi | Đưa vào mục Ngoài phạm vi (chưa hỗ trợ tìm theo tên người phụ trách) và chốt rõ trong spec ô tìm chỉ so khớp trên `title`. |
| 4 | Lọc theo người phụ trách, xong hay chưa, hạn từ ngày đến ngày; bật nhiều nút thì phải thỏa hết | Hà | Bộ lọc | Thành các tiêu chí lọc theo người phụ trách, trạng thái `done`, khoảng hạn ngày và tiêu chí kết hợp nhiều bộ lọc cùng lúc theo điều kiện AND. |
| 5 | Việc chưa đặt hạn thì không tính là việc có hạn trong tuần | Chị Linh | Bộ lọc | Thành tiêu chí trường hợp biên cho bộ lọc hạn ngày: các việc có `due_date` là `null` (như `#4`) bị loại khỏi kết quả khi lọc theo khoảng ngày. |
| 6 | Xóa hết chữ trong ô tìm, app vẫn gửi tham số rỗng: hiện cả danh sách | Hà | Ô tìm | Thành tiêu chí biên khi gửi tham số tìm kiếm rỗng hoặc chỉ gồm khoảng trắng: không báo lỗi và coi như không lọc theo từ khóa (trả đủ danh sách). |
| 7 | Không tìm thấy gì thì trả mảng rỗng | Hà | Dạng phản hồi | Thành tiêu chí khi không có việc nào khớp điều kiện tìm/lọc: trả HTTP `200` với mảng rỗng `[]`, không báo lỗi `404`. |
| 8 | Gửi tham số mà server không hiểu thì báo lỗi | Hà | Lỗi | Thành tiêu chí kiểm lỗi query: gửi bất kỳ tham số nào không nằm trong danh sách hỗ trợ đều trả HTTP `400` với mã lỗi `INVALID_QUERY`. |
| 9 | Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay | Hà | Dạng phản hồi | Thành ràng buộc cấu trúc phản hồi: trả về mảng JSON các việc giữ nguyên đủ 5 trường (`id`, `title`, `assignee_id`, `due_date`, `done`) như `GET /tasks` hiện tại. |
| 10 | Lần này chưa cần sắp xếp hay chia trang | Chị Linh | Ngoài phạm vi | Đưa vào mục Ngoài phạm vi (chưa làm sắp xếp và phân trang), giữ nguyên thứ tự việc như danh sách hiện nay. |
| 11 | Chiều nay ai đi lấy bánh sinh nhật cho Bình | An | Không liên quan | Bỏ qua, không đưa vào spec vì là tin nhắn sinh hoạt cá nhân không liên quan đến tính năng `GET /tasks`. |

## Phần D. Điều chưa ai nói

Ghi ít nhất 3 điều mà `requester-notes.md` **không** nói nhưng spec phải chốt (agent sẽ hỏi bạn, hoặc bạn tự quyết). Mỗi điều một gạch đầu dòng, viết thành câu hỏi.

- Tên chính xác của các tham số query mới trong `docs/api.md` (tìm kiếm, người phụ trách, hạn từ ngày, hạn đến ngày) sẽ đặt là gì (ví dụ `q`, `assignee_id`, `due_from`, `due_to`)?
- Bộ lọc khoảng hạn "từ ngày ... đến ngày ..." có bao gồm cả hai ngày biên (`>=` ngày bắt đầu và `<=` ngày kết thúc) hay không, và có cho phép chỉ truyền một đầu (chỉ từ ngày hoặc chỉ đến ngày) không?
- Khi truyền sai định dạng ngày (không phải `YYYY-MM-DD` hoặc ngày không có thật như `2026-02-30`), truyền ngày bắt đầu lớn hơn ngày kết thúc, hoặc truyền `assignee_id` không phải số nguyên dương thì trả HTTP `400` mã `INVALID_QUERY` phải không?
- Khi lọc với `assignee_id` là số nguyên hợp lệ nhưng không có việc nào hoặc không tồn tại thành viên đó (ví dụ `assignee_id=999`) thì trả HTTP `200` mảng rỗng `[]` hay trả lỗi?
- Nếu gửi giá trị rỗng cho các tham số lọc (như `assignee_id=`, `due_from=`) hoặc lặp lại cùng một tham số nhiều lần trên query string thì xử lý là bỏ qua hay trả `400 INVALID_QUERY`?

## Phần E. Preset quyền (không bắt buộc, chỉ khi đã cài Antigravity)

Mở Settings > General > Global Permissions > Permission preset, ghi preset đang chọn (Request Review, Auto hoặc Turbo): Request Review

## Tự kiểm trước khi nộp

- [x] Chạy `node check-sheet.js` (đứng ở thư mục bài, nơi có tệp này): mọi dòng phải là `Đạt`.
- [x] Phần A khớp đúng điều bạn thấy khi tự chạy lệnh (công cụ cũng chạy lại các lệnh đó để so).
- [x] Phần C mỗi dòng chỉ một chữ trong bảy chữ đã cho.
- [x] Phần D là câu hỏi mà `requester-notes.md` thật sự không trả lời.
