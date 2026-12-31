# Xé lịch cùng Ngân

Trang đếm ngược giao thừa 2027. HTML/CSS/JS thuần trong `index.html`, giọng nói trong thư mục `giong/`. Không cần build hay cài thư viện. Phông chữ tải từ Google Fonts.

## Chạy thử trên máy

```bash
python3 -m http.server 8000
```

Mở `http://localhost:8000`. Mở thẳng file bằng cách bấm đúp thì đài 104.5 sẽ không có giọng nói.

## Tổng duyệt

- Mở `index.html#tong-duyet`, hoặc chạm gáy đỏ của tờ lịch 5 lần liên tiếp: trang nhảy tới 20 giây cuối.
- Bấm "Đang xem thử. Về giờ thật" để quay lại.
- Khi gửi link cho người ấy, bỏ phần `#tong-duyet`.

Tem và ô vé số đã cạo được lưu trong trình duyệt của từng máy (localStorage).

## Đưa lên GitHub Pages

```bash
git init
git add .
git commit -m "Xe lich cung Ngan"
git branch -M main
git remote add origin https://github.com/<ten-tai-khoan>/<ten-repo>.git
git push -u origin main
```

Sau đó vào repo: **Settings > Pages > Deploy from a branch > main > / (root) > Save**.
Link có dạng `https://<ten-tai-khoan>.github.io/<ten-repo>/`.

Trang và mã nguồn công khai thì ai cũng đọc được lá thư. Muốn giữ repo riêng tư, có thể nối repo private với Cloudflare Pages, Netlify hoặc Vercel, không cần lệnh build.

## Sửa nội dung

Trong `index.html`:

| Tìm | Để sửa |
|---|---|
| `CHỈNH NỘI DUNG Ở ĐÂY` | Mốc giờ, 12 lời hẹn, lời đài, quẻ, câu trên dây ống bơ |
| `LÁ THƯ` | Nội dung thư |
| `<h1>` | Tên trên biển hiệu |

## Thay bằng giọng thật của bạn

Đài 104.5 phát ba file trong `giong/`. Giọng có sẵn là giọng máy (Supertonic 3).

| File | Câu |
|---|---|
| `ngan-oi.mp3` | Ngân ơi! |
| `anh-nho-em.mp3` | Anh nhớ em. |
| `yeu-em-nhieu.mp3` | Yêu em nhiều. |

Thu âm từng câu, lưu thành MP3 rồi ghi đè đúng tên file. Mỗi câu nên dưới 2 giây; nếu dài hơn, sửa mốc giây trong `VOICE` ở `index.html`.

## Phần không chạy khi tự host

Tính năng hai máy thấy tay nhau trực tiếp dùng nền tảng artifact của Claude (`claude.use('room')`). Trên host khác, đoạn này tự tắt và các trò còn lại vẫn chạy bình thường. Đếm ngược và pháo hoa giao thừa tính theo đồng hồ nên hai máy vẫn khớp nhau.
