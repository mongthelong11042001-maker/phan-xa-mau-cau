# Phản xạ mẫu câu tiếng Anh

App web (PWA – cài được lên máy tính/điện thoại) dành cho giáo viên dùng trên lớp để luyện phản xạ dịch câu cho học sinh: chọn lớp (1–12), chọn unit, trang sẽ hiện một câu (hoặc đoạn hội thoại ngắn) bằng tiếng Việt, học sinh dịch sang tiếng Anh, sau đó giáo viên bấm để hiện đáp án đúng.

Toàn bộ game và dữ liệu nằm trong một file `index.html` (không cần build). Các file còn lại (`manifest.webmanifest`, `sw.js`, `icons/`) chỉ để biến trang thành app cài được và dùng offline.

## Link app

👉 https://<tên-tài-khoản>.github.io/phan-xa-mau-cau/

(Link sẽ được cập nhật chính xác sau khi bật GitHub Pages.)

## Cách cài app lên máy

- **Máy tính (Chrome/Edge):** mở link, bấm biểu tượng "Cài đặt" ở cuối thanh địa chỉ.
- **Android (Chrome):** mở link, bấm nút ⋮, chọn "Thêm vào màn hình chính" hoặc "Cài đặt ứng dụng".
- **iPhone/iPad (Safari):** mở link, bấm nút Chia sẻ, chọn "Thêm vào màn hình chính".

Cài xong, app chạy như app thường (có icon riêng) và vẫn mở được khi không có mạng.

## Tạo file APK Android (tùy chọn)

Vào https://www.pwabuilder.com, dán link GitHub Pages của app ở trên, chọn Android, tải gói về rồi cài lên điện thoại.

## Cách cập nhật nội dung

1. Sửa trực tiếp file `index.html` (mở bằng VS Code hoặc trình soạn thảo text bất kỳ).
2. Mở `sw.js`, tăng số phiên bản, ví dụ `"pxmc-v1"` → `"pxmc-v2"` (lần sau `v3`...). **Bước này bắt buộc** — nếu quên, app đã cài trên máy học sinh/giáo viên sẽ không nhận bản mới.
3. Lưu các file, rồi commit và push lên GitHub:
   ```
   git add index.html sw.js
   git commit -m "Mô tả ngắn về thay đổi"
   git push
   ```
4. App đã cài sẽ tự nhận bản mới ở lần mở kế tiếp khi có mạng. Trang GitHub Pages cũng cập nhật sau vài chục giây đến vài phút.

## Cấu trúc dữ liệu (biến `BOOKS`)

Toàn bộ dữ liệu câu nằm trong biến `BOOKS` ở phần `<script>` của `index.html`. Mỗi lớp là một khóa số trong `BOOKS`, ví dụ `BOOKS[3]`, `BOOKS[4]`.

```js
BOOKS[3] = {
  name: "Tiếng Anh 3 Global Success",   // tên hiển thị
  vols: [[1,10],[11,20]],               // tập 1: unit 1–10, tập 2: unit 11–20
  units: ["Hello", "Our names", ...],   // tên các unit, theo đúng thứ tự
  P: { ... },     // các nhóm từ thay thế
  PAT: [ ... ]    // các mẫu câu
};
```

### Nhóm từ thay thế (`P`)

Mỗi nhóm từ là một mảng các từ, mỗi từ có dạng:

```js
["tiếng Việt", "tiếng Anh", { thông tin thêm (không bắt buộc) }]
```

Ví dụ:
```js
name: [["Ben","Ben",{p:he,g:"m"}], ["Mai","Mai",{p:she,g:"f"}]],
colour: [["xanh dương","blue"], ["đỏ","red"]],
```

Thông tin thêm hay dùng: `a` (mạo từ "a"/"an"), `pl` (dạng số nhiều), `g` (giống, để chọn đại từ phù hợp), `p`/`ps` (đại từ thay thế).

### Mẫu câu (`PAT`)

Mỗi mẫu câu có dạng:

```js
[số_unit, { tên_ô: "tên_nhóm_trong_P" }, [["câu Việt có {tên_ô}", "câu Anh có {tên_ô}"], ...], hàm_lọc]
```

- `số_unit`: unit mà mẫu câu này thuộc về.
- `{ tên_ô: "tên_nhóm" }`: khai báo các chỗ trống trong câu, mỗi chỗ trống lấy từ một nhóm trong `P`.
- Mảng câu: có thể là 1 câu đơn hoặc nhiều câu (hội thoại A–B), mỗi câu là `["câu tiếng Việt", "câu tiếng Anh"]`, dùng `{tên_ô}` để chèn từ đã chọn.
- `hàm_lọc` (không bắt buộc): hàm JavaScript nhận các từ đã chọn, trả về `true`/`false` để loại các kết hợp vô lý (ví dụ không cho "đi ngủ lúc 6 giờ sáng").

Xem `BOOKS[3]` và `BOOKS[4]` trong file làm mẫu đầy đủ.

### Thêm lớp mới

Lớp nào chưa có trong `BOOKS` sẽ tự hiện là "(sắp có)" trong ô chọn lớp — không cần sửa gì ở giao diện, chỉ cần thêm `BOOKS[số_lớp] = {...}` theo đúng cấu trúc trên.
