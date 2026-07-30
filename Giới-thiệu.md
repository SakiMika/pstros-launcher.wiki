**PSTROS NDS Laucher Build** là bản Pstros/KVM dùng để chạy nhanh các game J2ME từ file `.jar` nằm trên thẻ nhớ FAT.

Launcher phù hợp để:

- kiểm tra nhanh game có khởi động được hay không;
- thử khả năng tương thích của game với Pstros NDS;
- kiểm tra hiển thị, điều khiển và save;
- xác định game có cần chỉnh sửa riêng trước khi build standalone.

Launcher không nhúng cố định một game vào ROM. Khi khởi động, chương trình sẽ quét thẻ nhớ và hiển thị danh sách các file JAR tìm thấy.