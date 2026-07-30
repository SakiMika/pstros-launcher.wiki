**PSTROS NDS Laucher Build** là bản Pstros/KVM dùng để chạy nhanh các game J2ME từ file `.jar` nằm trên thẻ nhớ FAT.

Launcher phù hợp để:

- kiểm tra nhanh game có khởi động được hay không;
- thử khả năng tương thích của game với Pstros NDS;
- kiểm tra hiển thị, điều khiển và save;
- xác định game có cần chỉnh sửa riêng trước khi build standalone.

Launcher không nhúng cố định một game vào ROM. Khi khởi động, chương trình sẽ quét thẻ nhớ và hiển thị danh sách các file JAR tìm thấy.


**PSTROS NDS Laucher Build** is a Pstros/KVM launcher designed to quickly run J2ME `.jar` files directly from FAT storage on Nintendo DS and Nintendo DSi.

The launcher is useful for:

- checking whether a game can boot;
- testing Pstros NDS compatibility;
- testing graphics, controls and save support;
- identifying game-specific patches required before creating a standalone ROM.

The launcher does not embed one fixed game inside the ROM. At startup, it scans the SD card and displays the JAR files it finds.