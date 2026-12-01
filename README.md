# Zenlish - Tìm CV ứng viên (mockup)

Trang xem trực tiếp: https://yenylake.github.io/zenlish-tim-cv/

## Cấu trúc

- `index.html` - toàn bộ trang (HTML + CSS + một đoạn JavaScript nhỏ dựng danh sách học viên)
- `logo_crop.png` - logo Zenlish bản trắng
- `avatars/` - ảnh đại diện mẫu (ảnh miễn phí từ Unsplash)

## Sửa nội dung

- **Dữ liệu học viên** nằm trong mảng `const P=[...]` ở cuối `index.html`. Mỗi học viên có:
  - `n` tên, `r` vị trí, `s` trường · ngành
  - `st` trạng thái tìm việc, `loc` khu vực, `av` thời gian bắt đầu, `wm` hình thức làm việc
  - `sk` cấp độ 4 kỹ năng theo thứ tự Nghe, Nói, Đọc, Viết (ví dụ `"C1,C1,C1,B2"`)
  - `img` tên file ảnh trong `avatars/` (không có đuôi .jpg)
  - `sc` điểm TOEIC, `l` Listening, `rd` Reading
  - `v` thời lượng video (chỉ dùng cho học viên 990), `cl:1` nếu có Cover Letter
- Học viên **990** tự động hiện đủ Cover Letter, CV, Video và nhãn "Hồ sơ đầy đủ".
- **Màu sắc** nằm ở đầu phần `<style>`: xanh `--blue:#0037f4`, cam `--orange:#ff6600`, navy `--navy:#0b1f66`.
- Font: Be Vietnam Pro (Google Fonts).

## Xem thử trên máy

Mở thẳng `index.html` bằng trình duyệt là được, không cần cài gì.

## Cập nhật trang

Sửa xong, commit và push lên nhánh `main`. GitHub Pages tự cập nhật sau khoảng 1 phút.

Lưu ý: dùng dấu gạch ngắn "-", không dùng dấu gạch dài.
