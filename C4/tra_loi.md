# Bài thực hành Git – Lesson 04

## 1. Kiểm tra trạng thái ban đầu

Lệnh:
```bash
git status --short
```

Kết quả:
```text
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

## 2. Kiểm tra nội dung thay đổi

Lệnh:
```bash
git --no-pager diff
```

Kết quả:
- `src/app.js`: Nam thêm dòng in thời điểm cập nhật.
- `src/tasks.js`: Agent đổi trường `due` thành `dueDate`.
- `test/filters.test.js`: Agent sửa kết quả kiểm thử.

## 3. Khôi phục thay đổi của agent

Lệnh:
```bash
git restore src/tasks.js
git restore test/filters.test.js
```

Giữ nguyên thay đổi trong `src/app.js`.

## 4. Kiểm tra kiểm thử

Lệnh:
```bash
npm test
```

Kết quả: 4/4 test thành công.

## 5. Tạo commit

Lệnh:
```bash
git add src/app.js
git commit -m "In thời điểm cập nhật"
```

## 6. Kiểm tra cuối cùng

Lệnh:
```bash
git log --oneline
git status --short
npm test
```

Kết quả:
- Có đúng 2 commit.
- Commit mới nhất: `In thời điểm cập nhật`.
- `git status --short`: Không có thay đổi.
- Kiểm thử: 4/4 test thành công.