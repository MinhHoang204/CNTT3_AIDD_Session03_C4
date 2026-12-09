# Bài C4 - Bỏ khối ngoài yêu cầu, chạy lại lệnh cũ

| Khối diff trong `src/report.js` | Có trong yêu cầu không? | Quyết định | Bằng chứng (lệnh và kết quả) |
|---|---|---|---|
| `.filter(([, n]) => n > 0)` trong `overdueByOwner` | Không. Yêu cầu chỉ sửa phần trống của báo cáo riêng; thay đổi này làm mất các dòng 0 khỏi báo cáo chung. | Bỏ | `git diff -- src/report.js`: xác nhận dòng lọc đã bị xóa. `node src/app.js 2026-12-11 \| diff ban_luu.txt -`: không in gì, báo cáo chung khớp bản lưu. |
| `none` và fallback cho danh sách quá hạn trống | Có. Báo cáo riêng cần ghi `- Không có việc nào` ở phần không có việc. | Giữ | `npm test`: test “Bình: Quá hạn trống” đạt; kết quả chung `# tests 6`, `# pass 6`. |
| Tính `soon` riêng cho người và dùng `g.late.length` để quyết định dòng của phần Sắp đến hạn | Có, nhưng điều kiện đang kiểm tra nhầm phần Quá hạn. | Giữ `soon`; sửa điều kiện thành `soon.length` | Trước sửa, `npm test`: `# pass 4`, `# fail 2`; test Nam nhận việc quá hạn ở cuối, test Bình bị thay việc sắp đến hạn bằng dòng trống. Sau sửa, `npm test`: `# tests 6`, `# pass 6`. `node src/app.js 2026-12-11 Nam`: dòng cuối là `- Không có việc nào`. |

## Kiểm tra đầu ra

| Lệnh (Git Bash, trong `todo-c4`) | Kết quả |
|---|---|
| `npm test` | `# tests 6`, `# pass 6` |
| `node src/app.js 2026-12-11 \| diff ban_luu.txt -` | Không in gì; báo cáo chung không đổi |
| `node src/app.js 2026-12-11 Nam` | Dòng cuối: `- Không có việc nào` |
