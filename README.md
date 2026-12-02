# Patent Deadlines – bảng theo dõi thời hạn

Trang này **không chứa dữ liệu hồ sơ nào**. Mỗi người mở trang, bấm **Open file** và chọn file Excel
`2.2 REGISTRATION CASES_R_Patent.xlsx` của nhóm. File được đọc ngay trong trình duyệt trên máy của người đó,
**không tải lên GitHub hay bất kỳ máy chủ nào**.

> ⚠️ Không bao giờ đưa file Excel, file quy tắc (.docx) hay báo cáo PDF vào kho này.
> File `.gitignore` chỉ tự loại các file đó khi tải lên bằng **GitHub Desktop** hoặc dòng lệnh `git`.
> Khi kéo thả trên trang web github.com (**Upload files**), `.gitignore` **không** có tác dụng — phải tự kiểm tra danh sách file trước khi bấm Commit.

---

## 1. Đưa trang lên GitHub Pages (làm một lần)

1. Đăng nhập GitHub, bấm **New repository**.
   - Tên gợi ý: `patent-deadlines`.
   - Chọn **Public** (tài khoản miễn phí bắt buộc công khai mới dùng được Pages).
   - Không chọn thêm README.
2. Trong kho vừa tạo, bấm **Add file → Upload files**, kéo vào **4 file trong thư mục này**:
   `index.html`, `robots.txt`, `.nojekyll`, `.gitignore` (và có thể cả `README.md` này).
   - Nếu Windows ẩn file bắt đầu bằng dấu chấm, bật *View → Show → Hidden items* trong File Explorer.
3. Bấm **Commit changes**.
4. Vào **Settings → Pages**:
   - *Source*: **Deploy from a branch**
   - *Branch*: **main**, thư mục **/(root)** → **Save**.
5. Sau khoảng 1–2 phút, trang có địa chỉ:
   `https://<tên-tài-khoản>.github.io/patent-deadlines/`

Trang đã gắn thẻ `noindex` và file `robots.txt` để không xuất hiện trên Google. Tuy vậy, **ai có link vẫn mở được trang**,
họ chỉ thấy màn hình trống chờ chọn file Excel và các quy tắc tính hạn.

## 2. Cập nhật phiên bản mới

Khi có bản dashboard mới: vào kho → bấm vào `index.html` → biểu tượng bút chì *(Edit)* hoặc **Add file → Upload files**,
tải lên file mới **cùng tên `index.html`** → **Commit changes**. Sau 1–2 phút mọi người tải lại trang (Ctrl+F5) là có bản mới.

## 3. Hướng dẫn cho thành viên trong nhóm

**Trên máy tính (khuyên dùng Chrome hoặc Edge)**

1. Đồng bộ thư mục chứa file Excel của nhóm về máy (trên Teams/SharePoint: **Sync** hoặc **Add shortcut to OneDrive**).
2. Mở link của trang, bấm **Open file**, chọn file Excel trong thư mục đồng bộ. Trình duyệt hỏi quyền đọc file → **Cho phép**.
3. Từ đó dashboard **tự cập nhật** khi file Excel được lưu (Ctrl+S) hoặc OneDrive đồng bộ bản mới.
   Lần sau mở trang, bấm nút kết nối lại với file cũ, không cần chọn lại.

**Trên điện thoại / iPad**

1. Mở link của trang bằng Safari hoặc Chrome.
2. Bấm **Open file**, chọn file Excel từ ứng dụng Tệp, OneDrive, Google Drive hoặc bộ nhớ máy.
3. Điện thoại **không tự cập nhật**; khi Excel thay đổi, bấm **Open file** chọn lại.

**Gắn vào Teams**

Trong kênh của nhóm bấm **+ (Add a tab) → Website**, dán link của trang. Nếu trong tab Teams không chọn được file,
bấm biểu tượng mở ra trình duyệt.

## 4. Những gì được lưu trên máy người dùng

Chỉ các tùy chọn hiển thị (giao diện, sáng/tối, thanh bên thu gọn, tùy chọn báo cáo) và quyền truy cập file Excel đã chọn,
lưu trong trình duyệt của từng người. Không có dữ liệu hồ sơ nào được lưu trên GitHub.

## 5. Bảo mật đã áp dụng

- **Không gửi dữ liệu đi đâu:** trang có chính sách bảo mật nội dung (Content-Security-Policy) chặn mọi kết nối
  ra ngoài; chỉ cho tải phông chữ từ Google Fonts. Kể cả khi có lỗi, trình duyệt cũng không cho trang gửi dữ liệu đến máy chủ khác.
- **Chỉ đọc file Excel:** trang chỉ xin quyền *đọc*, không bao giờ ghi hay sửa file.
- **Chống chèn mã:** mọi nội dung lấy từ Excel đều được làm sạch trước khi hiển thị; ô Excel chứa mã HTML/JavaScript không chạy được.
- **Không lưu dữ liệu hồ sơ** trong trình duyệt; chỉ lưu tùy chọn hiển thị và quyền truy cập file đã chọn.
- **Không lộ đường dẫn trang** khi bấm sang trang khác (no-referrer), không xuất hiện trên công cụ tìm kiếm (noindex, robots.txt).
- Thư viện đều nhúng sẵn trong file, không tải mã từ máy chủ bên ngoài khi chạy.

## 6. Thành phần bên thứ ba (đã nhúng sẵn trong `index.html`)

| Thành phần | Giấy phép |
|---|---|
| SheetJS Community Edition 0.18.5 (đọc Excel) | Apache-2.0 |
| Chart.js 2.9.3 (biểu đồ) | MIT |
| Material Design Icons (biểu tượng, lấy từ mẫu Corona) | Apache-2.0 |
| Phong cách giao diện tham khảo: Corona (BootstrapDash), Elegent (ThemeWagon), React Reduction | MIT |
| Phông chữ Rubik, IBM Plex Sans, Poppins (tải từ Google Fonts khi có mạng) | SIL Open Font License |
