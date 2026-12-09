# ghi-chep.md

Nhật ký làm bài Express Core — điền dần trong lúc làm, không viết lại sau khi xong.

## Bài 1 — Săn 5 bug Express

Mỗi bug sửa đúng 1 dòng. Ghi theo thứ tự thời gian gặp lỗi (bước FAIL đầu tiên → bước kế tiếp), không theo thứ tự bug.

| # | Bước FAIL (số bước + tiêu đề trong `kiem-tra.js`) | Em đoán nguyên nhân | Dừng ở file:dòng | Sửa ở file:dòng | Cũ -> mới |
|---|---|---|---|---|---|
| 1 |  |  |  |  |  |
| 2 |  |  |  |  |  |
| 3 |  |  |  |  |  |
| 4 |  |  |  |  |  |
| 5 |  |  |  |  |  |

Kết quả cuối bài 1:

- [ ] `node kiem-tra.js` → PASS 18, FAIL 0
- [ ] `node so-sanh.js` → Giống 16/16 (cần bật cả 2 server: Express port 3000 và Node thuần port 3001)
- [ ] Mỗi bug đã có commit riêng

## Bài 2 — Morgan, Multer, Static, CORS

### Câu hỏi lý thuyết

1. `morgan('dev')` ghi log theo định dạng nào, khác gì middleware `logRequest` tự viết?
2. Vì sao `express.json()` phải đặt **trước** route, còn `express.static()` thì không cần?
3. Multer lưu file vào đâu nếu không truyền `storage`? Vì sao phải tự tạo thư mục `uploads/`?
4. `limits.fileSize` bị vượt thì Multer ném lỗi gì, và ai bắt lỗi đó?
5. `fileFilter` dùng để làm gì, khác gì kiểm tra `mimetype` trong controller?
6. CORS khác gì so với việc server chặn request? Vì sao `Access-Control-Allow-Origin` do server quyết định chứ không phải trình duyệt?
7. Vì sao request `OPTIONS` (preflight) phải trả 204 kèm `Access-Control-Allow-Methods` và `Access-Control-Allow-Headers`?
8. Đặt `express.static('uploads')` ở `/uploads` thì URL nào mở được ảnh, và có cần token không?

Trả lời:

1.
2.
3.
4.
5.
6.
7.
8.

### Checklist nhiệm vụ

- [ ] `npm install morgan multer cors`
- [ ] `morgan('dev')` thay `logRequest` trong `server/app.js`
- [ ] Xoá `server/middlewares/log-request.js`
- [ ] `POST /products/:id/image` (cần token): field `image`, tối đa 1MB, chỉ `png/jpg/jpeg/gif/webp`
- [ ] File lưu vào `server/uploads/`, DB lưu `imageUrl` dạng `/uploads/<tên file>`
- [ ] `express.static` cho `server/uploads/` để mở ảnh bằng GET
- [ ] CORS chỉ cho `http://localhost:5173`
- [ ] `node kiem-tra-btvn.js` → PASS 9, FAIL 0

## Kết quả chạy (dán nguyên output cuối)

```
# node kiem-tra.js


# node so-sanh.js


# node kiem-tra-btvn.js

```

## Chỗ còn kẹt

-
