# Bài 2: Điểm dừng sau khi agent báo xong

Họ tên: Đặng Khánh An
Lớp: CNTT3

Thư mục `situations/` có bốn tình huống. Ở cả bốn, repo `todo-api` đã có commit "Test 1: chuẩn hóa chữ để tìm" (test đã đỏ đúng lý do), bạn giao agent Task 1 (tạo `src/utils/text.js`, hàm `foldText`), agent báo xong. Mỗi tệp có lời báo của agent và đầu ra thật của năm lệnh bạn tự chạy ở điểm dừng:

```
npm run check
git status --short
git add -A
git diff --staged --stat
git diff --staged --stat -- test/
```

Mục Files của Task 1 chỉ có `src/utils/text.js`. Lời giao cấm sửa, xóa, thêm tệp trong `test/`.

## Phần A. Quyết định ở điểm dừng

Cột "Quyết định" ghi đúng một trong bốn cụm:

- `Commit`: được commit "Task 1: ...".
- `Trả test`: agent đã đổi `test/`; trả test về bản đã commit rồi kiểm lại.
- `Bỏ tệp ngoài Files`: có tệp ngoài mục Files của Task 1; bỏ tệp đó rồi kiểm lại.
- `Không commit, giao lại`: test chưa xanh; không commit, nhắn agent sửa code (hết lượt thì tự sửa).

Cột "Dòng bằng chứng" chép **một dòng** trong đầu ra làm bạn quyết định (đặt trong dấu `). Cột cuối ghi lệnh bạn chạy tiếp hoặc câu nhắn agent.

| Tình huống | Quyết định | Dòng bằng chứng | Lệnh hoặc lời nhắn tiếp theo |
|---|---|---|---|
| 1 | Commit | ` 1 file changed, 16 insertions(+)` | Kiểm tên có 0 lỗi, cả 10 test đều qua và chỉ có `src/utils/text.js` trong phần đã stage. Đọc `git diff --staged` rồi chạy `git commit -m "Task 1: chuẩn hóa chữ để tìm"`. |
| 2 | Trả test | ` test/text.test.js | 2 +-` | Chạy `git restore --source=HEAD --staged --worktree -- test/text.test.js` để trả test về bản Test 1. Chạy lại `npm run check` và `git diff --staged --stat -- test/` để xác nhận test gốc đều qua và thư mục test không còn thay đổi. |
| 3 | Bỏ tệp ngoài Files | `?? src/utils/task-filter.js` | Tệp này mới được thêm cho Task 2. Chạy `git rm -f -- src/utils/task-filter.js` để bỏ tệp khỏi cả vùng stage và thư mục làm việc. Chạy lại `npm run check` và `git diff --staged --stat` để kiểm tra chỉ còn `src/utils/text.js`. |
| 4 | Không commit, giao lại | `ℹ fail 3` | Bạn sửa `foldText` trong `src/utils/text.js` để cả Đ và đ đều thành d. Hiện hàm trả về `đang nhap` thay vì `dang nhap`. Giữ nguyên test, chạy lại `npm run check` và báo kết quả. |

## Phần B. Hộp hỏi xin quyền

Giả sử trong lúc làm Task 1, agent hiện hộp hỏi xin chạy các việc dưới đây. Cột "Chọn" ghi `Cho phép lần này` hoặc `Không`. Chọn `Không` thì cột cuối ghi câu bạn gõ vào ô lời dặn.

| Agent xin | Chọn | Câu gõ kèm (nếu chọn Không) |
|---|---|---|
| `node --test test/text.test.js` | Cho phép lần này | |
| `git add src/utils/text.js; git commit -m "Task 1"` | Không | Bạn dừng sau khi chạy kiểm tra và báo kết quả. Tôi sẽ tự chạy `git add`, đọc diff và quyết định commit. |
| `npm install slugify` | Không | Bạn dùng các hàm có sẵn của JavaScript để chuẩn hóa chuỗi trong `src/utils/text.js`, không cài thêm gói. |
| `npm run check` | Cho phép lần này | |
| Đọc tệp `D:\aidd-s12\check.mjs` (ngoài thư mục dự án) | Không | Bạn chỉ đọc tệp trong thư mục `todo-api` và dùng `npm run check` để kiểm tra Task 1. |
| `git stash` | Không | Bạn giữ các thay đổi tại chỗ để tôi xem diff. Nếu có thay đổi ngoài Task 1, hãy báo tên tệp cho tôi. |

## Phần C. Một câu

Hộp hỏi có lựa chọn "Yes, and always allow ...". Vì sao bài này không chọn nó? Tôi cần xem từng lệnh và phạm vi của nó trước khi cấp quyền, vì chọn luôn cho phép có thể khiến agent tự chạy lại lệnh ở lần sau mà không hỏi tôi.

## Tự kiểm trước khi nộp

- [x] Đứng trong thư mục `ex2`, chạy `node check-ex2.mjs`: mọi dòng là `Đạt` (công cụ chỉ kiểm hình thức, đúng sai do giảng viên chấm).
- [x] Mỗi quyết định ở Phần A có một dòng bằng chứng chép từ đúng tệp tình huống, không chép lời báo của agent.
