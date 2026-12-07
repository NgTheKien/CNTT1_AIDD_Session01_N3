# S01-N3 - Giữ phần đúng phạm vi, bỏ phần thừa

Việc được giao: đổi tên trường `due` thành `dueDate`. Chị Linh chỉ nhận đúng phần đổi tên.

Ghi chú: bài làm có dùng AI hỗ trợ theo sự đồng ý của giảng viên.

## Xem agent đã đổi gì

- `git status --short`: 4 tệp bị sửa (`package.json`, `src/app.js`, `src/filters.js`, `src/tasks.js`) và 1 tệp mới `src/tasks.backup.js`.
- `git status --short --ignored`: `data/` bị bỏ qua (`!!`). Đây là dữ liệu thật của nhóm, nằm ngoài git, nên không được đụng tới.
- `git diff <tệp>`: đọc từng tệp để quyết định giữ hay bỏ.
- `package.json` và `src/app.js` đi cùng nhau: agent tự "phát hành" bản 1.0.1. Việc này không được giao nên bỏ cả hai.

## Bảng quyết định

| Tệp | Giữ / Bỏ | Lý do | Lệnh đã dùng |
| --- | --- | --- | --- |
| `src/tasks.js` | Giữ | Chỉ đổi `due` thành `dueDate`, đúng việc được giao | `git diff src/tasks.js`, `git add src/tasks.js` |
| `src/filters.js` | Giữ | Đổi chỗ đọc `due` thành `dueDate`, cần để code chạy đúng sau khi đổi tên | `git diff src/filters.js`, `git add src/filters.js` |
| `src/app.js` | Bỏ | Agent thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');`, không liên quan đến đổi tên | `git diff src/app.js`, `git restore src/app.js` |
| `package.json` | Bỏ | Agent tự thêm `"version": "1.0.1"`; nâng phiên bản là việc không được giao | `git diff package.json`, `git restore package.json` |
| `src/tasks.backup.js` | Bỏ | Tệp agent tự tạo thêm, không được yêu cầu | `rm src/tasks.backup.js` |
| `data/tasks.json` | Giữ nguyên | Dữ liệu thật ngoài git; `git restore` không khôi phục được nếu mất, nên không dùng lệnh xóa hàng loạt | `git status --short --ignored` |

## Kết quả

- Commit `Đổi tên trường ngày hạn thành dueDate`: `git show --stat` cho thấy 2 tệp `src/filters.js`, `src/tasks.js`
- `git status --short --ignored`: chỉ `!! data/`
- `npm test`: `# tests 4`, `# pass 4`
- `node kiem_tra.js`: chạy trước khi thêm tệp này

Lưu ý: commit "Thêm tra_loi.md" nằm trên cùng, nên commit đổi tên là `HEAD~1`.
