# Chức năng Làm đẹp — thông số và cách làm

Tài liệu này mô tả đúng những gì `lam_dep.py` đang làm, đủ chi tiết để viết lại trong một phần mềm khác.
Mọi con số dưới đây lấy từ code đang chạy (bản ngày 29/11/2026).

## 1. Chức năng làm gì

- Làm trắng da và tô son môi cho người trong video, theo mặt nạ tính lại ở **từng khung hình**.
- Chỉnh màu toàn khung: sức sống, độ sáng, tương phản, nhiệt độ màu.
- Trong tool Ghép video, chỉ áp cho **clip hook** (đoạn mở đầu có bác sĩ). Phần sau và cảnh minh họa giữ nguyên.

## 2. Bảy tham số

| Tham số | Ý nghĩa | Khoảng | Mặc định trong code | Đang dùng trên máy |
|---|---|---|---|---|
| `trang` | Làm trắng da | 0 đến 100 | 30 | 30 |
| `son` | Độ đậm son môi | 0 đến 100 | 15 | 20 |
| `son_mau` | Màu son | `hong`, `do`, `cam` | `cam` | `hong` |
| `suc_song` | Sức sống màu (vibrance) | -100 đến 100 | 20 | 20 |
| `sang` | Độ sáng | -100 đến 100 | 0 | 0 |
| `tuong_phan` | Tương phản | -100 đến 100 | 0 | 0 |
| `nhiet` | Nhiệt độ màu, âm là lạnh, dương là ấm | -100 đến 100 | 0 | 0 |

Giá trị 0 nghĩa là tắt hiệu ứng đó. Cả bảy đều bằng 0 thì bỏ qua toàn bộ bước làm đẹp.
Chuỗi tham số truyền qua dòng lệnh có dạng `trang=30,son=20,son_mau=hong,suc_song=20,sang=0,tuong_phan=0,nhiet=0`.

## 3. Thứ tự xử lý một khung hình

1. Dò 478 điểm mốc khuôn mặt.
2. Làm mượt điểm mốc so với khung trước.
3. Cắt vùng quanh mặt và cổ, đổi sang không gian màu YCrCb.
4. Dựng mặt nạ da và mặt nạ môi, giá trị từ 0 đến 1.
5. Làm trắng da theo mặt nạ da.
6. Tô son theo mặt nạ môi.
7. Đổi lại sang BGR, dán vào khung.
8. Chỉnh màu toàn khung bằng bộ lọc của ffmpeg lúc mã hóa.

Bước 1 đến 7 chỉ chạm vào vùng mặt. Bước 8 áp lên cả khung.

## 4. Dò khuôn mặt

- Thư viện: MediaPipe Face Landmarker, model `face_landmarker.task` (bản float16, khoảng 3,7 MB), cho 478 điểm.
- Chế độ video (theo dõi liên tục), chỉ lấy 1 khuôn mặt.
- Ba ngưỡng tin cậy (phát hiện, hiện diện, theo dõi) đều là 0,5.
- Khung được thu nhỏ sao cho cạnh dài còn khoảng 960 px trước khi dò, rồi nhân tọa độ về kích thước gốc.
- Mốc thời gian đưa cho MediaPipe phải tăng dần: `ts_ms = số khung × 1000 / fps`.

**Làm mượt và xử lý khi mất mặt**

- Nếu điểm lệch nhiều nhất so với khung trước dưới 40 px: `điểm = 0,6 × điểm mới + 0,4 × điểm cũ`.
- Lệch từ 40 px trở lên (chuyển cảnh, quay đầu nhanh): dùng thẳng điểm mới.
- Không dò thấy mặt: giữ điểm cũ tối đa 15 khung, sau đó bỏ hiệu ứng cho tới khi thấy mặt lại.

## 5. Vùng xử lý

Gọi `fw`, `fh` là chiều rộng và chiều cao của viền mặt gốc (đa giác FACE_OVAL).

- **Kéo trán:** viền MediaPipe dừng dưới chân tóc. Các điểm viền nằm trên đường ngang mắt được đẩy lên thêm `t × fh × 0,30`, với `t` chạy từ 0 ở ngang mắt tới 1 ở đỉnh trán.
- **Vùng cắt:** khung bao viền mặt đã kéo trán, cộng thêm `0,5 × fh` xuống dưới cho cổ, nới `15% × fw` hai bên và `12% × fh` trên dưới.
- Vùng cắt nhỏ hơn 8 px một chiều thì bỏ qua khung đó.

Không gian màu: YCrCb 8 bit kiểu OpenCV (`COLOR_BGR2YCrCb`), Cr và Cb có gốc ở 128.

## 6. Mặt nạ da

1. Tô đặc đa giác mặt đã kéo trán.
2. Tô thêm cổ: đường hàm (JAW) nối với chính nó dịch xuống `0,45 × fh`.
3. Trừ đi hai mắt, hai lông mày và khoang miệng (LIPS_INNER). Vùng trừ được nở ra bằng nhân elip cỡ `3% × fw` (số lẻ, ít nhất 3).
4. Làm mờ Gaussian với sigma `2% × fw` (ít nhất 1).
5. Nhân với **cổng màu da** để loại tóc, gọng kính, áo:

```
cong = ramp((Cr - 134) / 8) × ramp((176 - Cr) / 8)
     × ramp((Cb - 72) / 8)  × ramp((130 - Cb) / 8)
     × ramp((Y - 50) / 30)
ramp(x) = kẹp x vào [0, 1]
```
Nghĩa là da hợp lệ có Cr trong khoảng 134 đến 176, Cb trong khoảng 72 đến 130, hai đầu mờ dần trong 8 mức. Y dưới 50 loại hẳn, từ 50 lên 80 mờ dần. Cổng được làm mờ Gaussian sigma 2 trước khi nhân.

## 7. Mặt nạ môi

1. Tô viền môi ngoài (LIPS_OUTER), khoét viền môi trong (LIPS_INNER) để lộ răng và khoang miệng.
2. Làm mờ Gaussian sigma `1,2% × fw` (ít nhất 1).
3. Nhân với cổng bỏ răng:

```
sac = sqrt((Cr - 128)² + (Cb - 128)²)
moi = moi × ramp((sac - 5) / 6) × ramp((205 - Y) / 25)
```
Điểm ảnh gần như không màu (sac dưới 5) hoặc quá sáng (Y trên 205) là răng, bị loại.

## 8. Công thức làm trắng da

Đặt `t = trang / 100`, `da` là mặt nạ da.

```
gamma = 1 - 0,45 × t
Y_moi = 255 × (Y / 255) ^ gamma          # nâng tông giữa, tính sẵn bằng bảng tra 256 mức
Y  = Y  + (Y_moi - Y) × da
Cr = Cr - (Cr - 128) × 0,3 × t × da      # bớt bão hòa, da bớt đỏ vàng
Cb = Cb - (Cb - 128) × 0,3 × t × da
```
Ví dụ: `trang = 30` cho gamma 0,865. `trang = 100` cho gamma 0,55.

## 9. Công thức son môi

Đặt `s = son / 100`, `w = moi × s`.

```
Cr = Cr + (Cr - 128) × 0,3 × w + dCr × w
Cb = Cb + dCb × w
Y  = Y × (1 - (1 - he_so_sang) × w)
```

| Màu son | dCr | dCb | he_so_sang |
|---|---|---|---|
| `hong` (hồng tự nhiên) | +22 | +2 | 0,97 |
| `do` (đỏ) | +32 | -6 | 0,93 |
| `cam` (cam đất) | +26 | -16 | 0,95 |

Ba số trên là mức ở `son = 100`. Sau bước này kẹp Y, Cr, Cb về 0 đến 255 rồi đổi lại BGR.

## 10. Chỉnh màu toàn khung

Dùng ba bộ lọc ffmpeg, nối theo đúng thứ tự này. Tham số nào bằng 0 thì bỏ bộ lọc đó.

| Tham số | Bộ lọc ffmpeg | Quy đổi |
|---|---|---|
| `suc_song` | `vibrance=intensity=X` | `X = suc_song / 100` |
| `sang` | `eq=brightness=B` | `B = sang / 100 × 0,25` |
| `tuong_phan` | `eq=contrast=C` | `C = 1 + tuong_phan / 100 × 0,6` |
| `nhiet` | `colortemperature=temperature=K` | `K = 6500 - nhiet × 20` |

Lưu ý với nhiệt độ màu: số Kelvin thấp hơn cho ảnh ấm hơn, nên `nhiet` dương thì trừ. `nhiet = 100` cho 4500 K, `nhiet = -100` cho 8500 K.
Với cấu hình đang dùng, chuỗi bộ lọc chỉ là `vibrance=intensity=0.200`.

## 11. Mã hóa và lưu kết quả

- Đọc khung bằng OpenCV, xử lý, đẩy dữ liệu thô BGR24 qua đường ống sang ffmpeg.
- Mã hóa: `libx264`, preset `veryfast`, `crf 16`, `yuv420p`, `+faststart`.
- Tiếng lấy nguyên từ file gốc, không mã hóa lại.
- Kết quả được lưu lại để dùng lần sau. Tên file gắn mã băm 10 ký tự của: tên, kích thước, thời điểm sửa của file nguồn, số giây xử lý và chuỗi tham số. Đổi bất cứ thứ gì trong đó thì làm lại.

## 12. Danh sách chỉ số điểm mốc

Chỉ số theo lưới 478 điểm của MediaPipe Face Mesh.

```
FACE_OVAL  = 10, 338, 297, 332, 284, 251, 389, 356, 454, 323, 361, 288, 397, 365, 379, 378, 400, 377, 152,
             148, 176, 149, 150, 136, 172, 58, 132, 93, 234, 127, 162, 21, 54, 103, 67, 109
JAW        = 93, 132, 58, 172, 136, 150, 149, 176, 148, 152, 377, 400, 378, 379, 365, 397, 288, 361, 323
LIPS_OUTER = 61, 185, 40, 39, 37, 0, 267, 269, 270, 409, 291, 375, 321, 405, 314, 17, 84, 181, 91, 146
LIPS_INNER = 78, 191, 80, 81, 82, 13, 312, 311, 310, 415, 308, 324, 318, 402, 317, 14, 87, 178, 88, 95
LEFT_EYE   = 33, 7, 163, 144, 145, 153, 154, 155, 133, 173, 157, 158, 159, 160, 161, 246
RIGHT_EYE  = 362, 382, 381, 380, 374, 373, 390, 249, 263, 466, 388, 387, 386, 385, 384, 398
LEFT_BROW  = 70, 63, 105, 66, 107, 55, 65, 52, 53, 46
RIGHT_BROW = 300, 293, 334, 296, 336, 285, 295, 282, 283, 276
```

## 13. Mã giả

```
cho mỗi khung:
    diem = do_478_diem(khung thu nhỏ cạnh dài 960)
    nếu có diem:
        nếu lệch tối đa so với diem_cu < 40 px: diem = 0,6 × diem + 0,4 × diem_cu
        diem_cu = diem; dem_mat = 0
    ngược lại nếu có diem_cu và dem_mat < 15:
        diem = diem_cu; dem_mat += 1
    ngược lại:
        diem = không có; diem_cu = không có

    nếu có diem và (trang > 0 hoặc son > 0):
        vung = khung bao mặt đã kéo trán + cổ, có nới lề
        ycc = BGR sang YCrCb (số thực)
        da, moi = dựng hai mặt nạ (mục 6 và 7)
        áp làm trắng (mục 8), áp son (mục 9)
        dán vùng đã sửa vào khung
    gửi khung cho bộ mã hóa
bộ mã hóa áp thêm bộ lọc toàn khung (mục 10)
```

## 14. Phần mềm cần có

- MediaPipe (kèm model Face Landmarker), NumPy, OpenCV, ffmpeg.
- Trong dự án này MediaPipe nằm ở môi trường Python riêng `venv_lamdep`, vì nó kéo theo bản NumPy mới làm hỏng các công cụ khác dùng chung môi trường.
- Bước áp hiệu ứng chỉ cần NumPy và OpenCV. Chỉ bước dò mặt mới cần MediaPipe.

## 15. Lưu ý khi làm lại ở phần mềm khác

- Mọi kích thước mặt nạ (nở, làm mờ, kéo trán, cổ) tính theo tỷ lệ với `fw` hoặc `fh`, nên chạy được ở mọi độ phân giải. Riêng ngưỡng 40 px để làm mượt và sigma 2 của cổng màu là số tuyệt đối, đặt theo video dọc 1080 × 1920.
- Ngưỡng cổng màu da (Cr 134 đến 176, Cb 72 đến 130) được chỉnh cho da người Việt dưới ánh sáng trong nhà. Da rất sáng, rất tối hoặc ánh sáng màu lạ có thể rơi ra ngoài cổng, khi đó cần nới ngưỡng.
- Phải áp da và môi trước, chỉnh màu toàn khung sau. Đổi thứ tự thì cổng màu da sẽ lệch.
- Ảnh xem thử phải đi đúng hai bước như video (NumPy cho da và môi, ffmpeg cho toàn khung) thì mới "thấy sao ra vậy".
- Nếu không dùng ffmpeg, cần tự viết lại ba bộ lọc `vibrance`, `eq`, `colortemperature` cho khớp. Phần này tài liệu không mô tả công thức bên trong của ffmpeg.
