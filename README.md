# Year End Gala 2026 - Look Back

Slideshow ảnh chạy trên trình duyệt, không cần internet. Chuyển ảnh bằng WebGL (15 hiệu ứng),
nền thương hiệu Ashley cố định (cùng tông cam - đen với app luckydraw, font Montserrat nhúng sẵn), và phi thuyền cam bay dần tới đích "Next Level 2027" theo từng ảnh.

## Cấu trúc

| File | Vai trò |
|------|---------|
| `index.html`, `style.css` | Khung trang, lớp thương hiệu (nền, logo, slogan), màn hình bắt đầu/kết thúc |
| `app.js` | Engine: WebGL, timeline, điều khiển, bảng thử hiệu ứng |
| `effects.js` | Thư viện hiệu ứng: 14 shader GLSL (định dạng gl-transitions) |
| `import.js` | Nhập ảnh thật bằng kéo thả / chọn file / chọn thư mục (chỉ ở màn hình bắt đầu) |
| `ship.js` | Phi thuyền (ảnh `assets/ship.png`), đường đứt khúc chuyển động, đường bay, cổng đích và pháo hoa |
| `assets/ship.png` | Hình phi thuyền thiết kế riêng, đã xoay ngang, nền trong suốt, thân phẳng theo dáng logo Ashley, kính buồng lái màu trắng (thay file này để đổi tàu) |
| `assets/fonts/` | Font Montserrat (OFL) dùng chung với luckydraw, chạy offline |
| `config.js` | Mọi thông số: nhịp chiếu, hiệu ứng, màu brand, slogan, nhạc |
| `assets/music.mp3` | Nhạc nền (2:06, khoảng 120 BPM), phát khi bấm logo, tự giảm âm lượng khi slideshow kết thúc. Đổi nhạc: thay file này hoặc sửa `music` trong `config.js` |
| `assets/logo.svg` | Logo Ashley (tam giác cam, vector) |
| `photos.js` | Danh sách ảnh (hiện là ảnh demo) |
| `prepare_photos.py` | Tạm thời: nén ảnh gốc và ghi `photos.js` (sẽ thay bằng import trong trình duyệt) |

## Dùng

1. (Khi có ảnh thật) `pip install pillow` rồi `python3 prepare_photos.py /duong/dan/anh_goc`
2. Mở `index.html` bằng Chrome hoặc Edge. Màn hình mở đầu là của admin (nhập ảnh, kiểm tra), bấm **Hoàn tất** để chuyển sang màn hình chờ chỉ có chữ "Year End Gala 2026" và logo Ashley ở góc trên trái. **Bấm vào logo Ashley** để bắt đầu chiếu (phím Enter hoặc Space cũng được).
3. Nhấn **T** để mở bảng thử hiệu ứng: bấm ▶ để xem từng hiệu ứng, bỏ chọn cái không thích,
   bật "Chậm ×3" để xem kỹ, rồi **Copy config** và dán dòng `transitions: [...]` vào `config.js`.

## Phi thuyền "Next Level 2027"

Phi thuyền là hình thiết kế riêng (`assets/ship.png`, mũi hướng phải), bay ngang trên đường bay ở dưới cùng.
Mỗi ảnh là một chấm; mỗi lần chuyển ảnh tàu bay tới chấm kế tiếp. Các đường đứt khúc phía sau tàu được vẽ bằng code:
khi tàu lao tới chúng dài ra và các đoạn chạy ra sau nhanh hơn, khi giữ ảnh chúng ngắn lại và trôi chậm.
Tới ảnh cuối, tàu vào cổng "Next Level 2027", slogan bừng sáng, pháo hoa nổ ra và các đường đứt khúc thưa dần.
Chỉnh kích thước chung của tàu, lửa đuôi và các vệt khói bằng `k` trong `ship.js` (hiện 0.7), kích thước riêng của tàu bằng `shipWidth`, vị trí/màu/độ dài từng đường trong mảng `lanes`.

## Nhập ảnh thật (trước giờ chiếu ~20 phút)

Chưa có ảnh thì tool tự tạo 30 ảnh nháp để dựng và duyệt hiệu ứng. Khi có ảnh thật:
1. Mở `index.html` (Chrome/Edge). Ở màn hình bắt đầu bấm **⚙ Nhập ảnh** (hoặc phím **I**), hoặc kéo thả thẳng ảnh/thư mục vào cửa sổ.
2. Ảnh tự thu nhỏ (cạnh dài tối đa 2560px) và xoay đúng chiều theo EXIF ngay trên máy, không gửi đi đâu. Có thể thả nhiều lần, ảnh trùng tên được bỏ qua.
3. Chọn thứ tự (theo tên file hoặc theo thời gian file), bấm ✕ trên ảnh để bỏ ảnh. Số ảnh thay đổi thì phi thuyền tự chia lại các chặng.
4. Bấm **Xong**, rồi **Hoàn tất**. Từ lúc đó bảng nhập ảnh và nút ⚙ ẩn hẳn khỏi màn hình chính (phím I và kéo thả cũng không còn tác dụng).

Ảnh import được nhớ trong trình duyệt (IndexedDB), nên F5 không bị mất. Muốn quay về ảnh nháp: **Xóa ảnh đã import**.
Ảnh HEIC (iPhone) Chrome chưa đọc được, hãy xuất sang JPG trước.

## Phím tắt

Space: tạm dừng · ← / →: ảnh trước/sau · F: toàn màn hình · M: nhạc · R: chiếu lại · T: bảng hiệu ứng

## Thêm hiệu ứng mới

Hiệu ứng shader: thêm một mục vào `effects.js` với hàm `vec4 transition(vec2 uv)` (có thể dán từ
gl-transitions.com, kiểm tra license từng shader). 

## Chạy thử với ảnh demo

`photos.js` (ảnh thật) được git bỏ qua vì repo là public. Để thử nhanh:

```
pip install pillow
python3 tools/make_demo_photos.py demo_src      # tạo 30 ảnh giả
python3 prepare_photos.py demo_src --sort name  # ghi photos.js
```

## Lưu ý

- Repo public: không commit ảnh thật của buổi tiệc, và cân nhắc việc đưa logo Ashley chính thức vào repo
  (`assets/logo.svg` là logo Ashley, nếu không muốn để công khai thì thêm vào `.gitignore`).

- Ảnh được nhúng vào `photos.js` vì Chrome không cho WebGL đọc ảnh rời từ `file://`.
  Chức năng import trong trình duyệt sẽ không cần bước này.
- Thử trên đúng laptop và projector trước buổi tiệc. Tắt chế độ ngủ và thông báo của máy.
