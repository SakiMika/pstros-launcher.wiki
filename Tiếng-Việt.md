# PSTROS NDS LAUCHER BUILD

**Chơi thử nhanh game J2ME trực tiếp từ thẻ nhớ trên Nintendo DS/DSi.**  

> Tên dự án được giữ nguyên là **PSTROS NDS LAUCHER BUILD**.  

---

## Tiếng Việt

### 1. Giới thiệu

**PSTROS NDS Laucher Build** là bản Pstros/KVM dùng để chạy nhanh các game J2ME từ file `.jar` nằm trên thẻ nhớ FAT.

Launcher phù hợp để:

- kiểm tra nhanh game có khởi động được hay không;
- thử khả năng tương thích của game với Pstros NDS;
- kiểm tra hiển thị, điều khiển và save;
- xác định game có cần chỉnh sửa riêng trước khi build standalone.

Launcher không nhúng cố định một game vào ROM. Khi khởi động, chương trình sẽ quét thẻ nhớ và hiển thị danh sách các file JAR tìm thấy.

### 2. Mục đích sử dụng

```text
Chép JAR vào thẻ nhớ
        ↓
Mở Pstro Laucher
        ↓
Chọn game
        ↓
Chạy thử nhanh
```

Bản launcher chủ yếu dùng để **kiểm tra tương thích**, không phải bản phát hành tối ưu cho từng game.

### 3. Tính năng

- Quét các file `.jar` trên FAT.
- Hiển thị danh sách game để lựa chọn.
- Đọc `META-INF/MANIFEST.MF` trong JAR.
- Tự xác định:
  - tên MIDlet;
  - class khởi động;
  - thông tin game cơ bản.
- Chạy JAR trực tiếp từ thẻ nhớ.
- Hỗ trợ cấu hình phím đơn.
- Hỗ trợ combo hai phím.
- Có tab log để kiểm tra lỗi runtime.
- Hỗ trợ RMS save khi game tương thích.
- Mỗi game sử dụng file save và file cấu hình phím riêng.

### 4. Cách sử dụng

Chép file launcher và các game JAR vào thẻ nhớ:

```text
SD:/
├── pstro_launcher.nds
├── Game1.jar
├── Game2.jar
└── j2me/
    └── Game3.jar
```

Sau đó mở:

```text
pstro_launcher.nds
```
Vì màn hình nds chỉ có kích thước 256 x 192 nên nguyến nghị chơi những game 176 x 208 hoặc nhỏ hơn
Launcher sẽ quét FAT và hiển thị danh sách game.

Điều khiển danh sách:

```text
UP / DOWN       Chọn game
LEFT / RIGHT    Chuyển nhanh trong danh sách
A / START       Chạy game đang chọn
B               Quét lại thẻ nhớ
Touch           Chạm để chọn game
```

Sau khi game chạy, màn hình dưới sẽ chuyển sang giao diện cài phím và log.

### 5. Cấu hình phím

Các phím J2ME có thể gán:

```text
LS
RS
1
3
5
7
9
*
0
#
```

D-pad được cố định:

```text
UP    = 2
LEFT  = 4
RIGHT = 6
DOWN  = 8
```

Tab `single` dùng để gán một phím NDS cho một phím J2ME.

Tab `combo` dùng để gán tổ hợp hai phím NDS cho một phím J2ME.

Ví dụ:

```text
L + A = 9
R + A = RS
```

Cấu hình được lưu riêng cho từng game.

### 6. Save

Launcher hỗ trợ lưu dữ liệu RMS vào thẻ nhớ khi game tương thích với backend RMS của Pstros.

File save thường có dạng:

```text
fat:/<ten_game>.sav
```

Ví dụ:

```text
fat:/diamond_rush.sav
fat:/zenonia.sav
```

Lưu ý:

- không phải mọi game đều sử dụng RMS giống nhau;
- một số game có DRM hoặc RecordStore đặc biệt;
- một số game cần bộ lọc save riêng;
- save có thể hoạt động không đầy đủ trong launcher;
- không nên dùng chung save giữa các game khác nhau.

Launcher được thiết kế để kiểm tra nhanh. Với game cần save ổn định lâu dài, nên build riêng bản standalone.

### 7. Không hỗ trợ âm thanh

**PSTROS NDS Laucher Build không hỗ trợ âm thanh.**

Launcher chạy game ở chế độ tắt tiếng để:

- giảm mức sử dụng RAM;
- tránh lỗi `OutOfMemoryError`;
- tránh phải chuyển đổi âm thanh của mọi JAR trên thẻ nhớ;
- giữ launcher gọn và phù hợp cho việc kiểm tra tương thích.

Âm thanh J2ME thường sử dụng các định dạng như:

```text
MIDI
AMR
WAV
IMA-ADPCM
```

Nintendo DS không thể phát trực tiếp toàn bộ các định dạng này thông qua backend hiện tại. Nhạc và hiệu ứng cần được quét, chuyển đổi và nhúng riêng cho từng game.

### 8. Khi nào nên build standalone?

Sau khi xác nhận game chạy được trong launcher, nên build riêng bản standalone nếu muốn:

- có âm thanh;
- save ổn định hơn;
- khởi động trực tiếp vào game;
- không cần chọn JAR;
- có icon và tên ROM riêng;
- giảm lỗi do đọc JAR từ FAT;
- tối ưu cấu hình riêng cho từng game.

Bản standalone sử dụng cơ chế:

```text
1 game J2ME → 1 ROM .nds
```

Nhạc và hiệu ứng có thể được chuyển sang PCM native rồi nhúng ngoài Java heap.

### 9. Yêu cầu build

- Windows;
- devkitPro;
- devkitARM;
- libnds;
- Calico;
- Python 3.

Biến môi trường:

```text
DEVKITPRO
DEVKITARM
```

Build bằng:

```bat
clean.bat
build.bat
```

### 10. Thông tin ROM mặc định

```text
Tên ROM: Pstro Laucher
Mã ROM: J2DS
File ROM: pstro_launcher.nds
Âm thanh: Không hỗ trợ
Save: Có hỗ trợ khi tương thích
```

### 11. Báo lỗi

Khi báo lỗi, nên gửi:

- ảnh màn hình trên;
- ảnh màn hình dưới;
- file `last_build.log`;
- tên file JAR;
- file save nếu lỗi xảy ra sau khi mở lại game;
- mô tả chính xác bước gây treo hoặc thoát.

---
## Trạng thái dự án

Dự án đang trong giai đoạn thử nghiệm. Mức độ tương thích phụ thuộc vào từng game J2ME.

Launcher được thiết kế để kiểm tra nhanh. Để có trải nghiệm tốt nhất, hãy build riêng bản standalone cho từng game.