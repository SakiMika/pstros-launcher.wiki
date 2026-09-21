# PSTROS Launcher for TWiLight Menu++

## Tiếng Việt

### Yêu cầu

- Nintendo DS / DSi / 3DS đã có môi trường chạy homebrew.
- **TWiLight Menu++ bản Nightly có hỗ trợ Custom Launcher.**
- Không dùng TWiLight Menu++ v27.24.1 Stable cho tính năng này vì bản đó chưa hiển thị file `.jar` thông qua `config.jar.ini`.
- PSTROS Launcher đã được build với hỗ trợ ARGV.

### 1. Cập nhật TWiLight Menu++

Cài **TWiLight Menu++ Nightly** lên thẻ SD theo cách cài đặt thông thường.

Sau khi cập nhật, khởi động TWiLight Menu++ ít nhất một lần để chắc chắn bản Nightly hoạt động bình thường.

### 2. Chép PSTROS Launcher

Chép:

```text
pstro_launcher.nds
```

vào:

```text
/_nds/TWiLightMenu/emulators/
```

Đường dẫn cuối cùng phải là:

```text
/_nds/TWiLightMenu/emulators/pstro_launcher.nds
```

**Không đổi tên file này** nếu `config.jar.ini` vẫn sử dụng đường dẫn mặc định trên.

### 3. Cài cấu hình JAR

Chép:

```text
config.jar.ini
```

vào:

```text
/_nds/TWiLightMenu/extras/
```

Đường dẫn cuối cùng:

```text
/_nds/TWiLightMenu/extras/config.jar.ini
```

Cấu hình sử dụng:

```ini
[LAUNCHER]
HANDLER=direct
LAUNCHER_PATH=/_nds/TWiLightMenu/emulators/pstro_launcher.nds
ICON=unk
BANNER_PATH=/_nds/TWiLightMenu/extras/pstros_java.png
ARG=%PATH%
EXTRA_ARGS=
BOOST_CPU=1
BOOST_VRAM=-1
DS_MODE=0
DATA_DIRS=
RESOLVE=sd-first
NTR_SD_RELAUNCH=1
LIST_IF=
ADDON=base
```

`ARG=%PATH%` cho phép TWiLight Menu++ truyền **đường dẫn của chính file JAR đang được chọn** cho PSTROS.

Do đó tên game không cần được định trước.

Ví dụ tất cả các file sau đều có thể hoạt động:

```text
Diamond Rush.jar
Doom RPG.jar
game.jar
My Game 2009.jar
ABC.JAR
```

### 4. Cài icon Java

Chép:

```text
pstros_java.png
```

vào:

```text
/_nds/TWiLightMenu/extras/
```

Đường dẫn cuối cùng:

```text
/_nds/TWiLightMenu/extras/pstros_java.png
```

Icon này sẽ được sử dụng làm icon chung cho các file `.jar`.

### 5. Chép game Java

Có thể đặt file `.jar` ở bất kỳ thư mục phù hợp nào trên thẻ SD.

Ví dụ:

```text
/roms/j2me/
```

Cấu trúc ví dụ:

```text
SD:/
├─ roms/
│  └─ j2me/
│     ├─ Diamond Rush.jar
│     ├─ Doom RPG.jar
│     └─ Prince of Persia.jar
│
└─ _nds/
   └─ TWiLightMenu/
      ├─ emulators/
      │  └─ pstro_launcher.nds
      │
      └─ extras/
         ├─ config.jar.ini
         └─ pstros_java.png
```

### 6. Chạy game

Mở TWiLight Menu++ và đi tới thư mục chứa game Java.

Các file:

```text
*.jar
```

sẽ xuất hiện trực tiếp trong trình duyệt của TWiLight Menu++ với icon Java.

Chọn game và nhấn **A**.

Luồng khởi động:

```text
Game.jar
   ↓
TWiLight Menu++
   ↓
pstro_launcher.nds
   ↓
ARGV: đường dẫn Game.jar
   ↓
PSTROS
   ↓
Java game
```

Không cần tạo file `.argv` riêng cho từng game và không cần đổi tên game theo mẫu cố định.

### Nếu file JAR không xuất hiện

Kiểm tra các mục sau:

1. Đang sử dụng **TWiLight Menu++ Nightly**, không phải v27.24.1 Stable.
2. File này tồn tại thật:

```text
/_nds/TWiLightMenu/emulators/pstro_launcher.nds
```

3. File này tồn tại:

```text
/_nds/TWiLightMenu/extras/config.jar.ini
```

4. `LAUNCHER_PATH` trong `config.jar.ini` trùng chính xác với vị trí của `pstro_launcher.nds`.
5. File game có phần mở rộng:

```text
.jar
```

TWiLight Menu++ có thể ẩn hoàn toàn extension `.jar` nếu launcher được khai báo nhưng file launcher tương ứng không tồn tại.

---

# English

## Requirements

- A Nintendo DS / DSi / 3DS capable of running homebrew.
- **A TWiLight Menu++ Nightly build with Custom Launcher support.**
- Do not use TWiLight Menu++ v27.24.1 Stable for this feature, as that release does not expose `.jar` files through `config.jar.ini`.
- An ARGV-enabled build of PSTROS Launcher.

## 1. Install TWiLight Menu++ Nightly

Install a **TWiLight Menu++ Nightly** build to your SD card using the normal TWiLight Menu++ installation procedure.

Launch TWiLight Menu++ at least once after updating to make sure the Nightly build is working correctly.

## 2. Install PSTROS Launcher

Copy:

```text
pstro_launcher.nds
```

to:

```text
/_nds/TWiLightMenu/emulators/
```

The final path must be:

```text
/_nds/TWiLightMenu/emulators/pstro_launcher.nds
```

Do not rename this file unless you also update `LAUNCHER_PATH` inside `config.jar.ini`.

## 3. Install the JAR launcher configuration

Copy:

```text
config.jar.ini
```

to:

```text
/_nds/TWiLightMenu/extras/
```

The final path should be:

```text
/_nds/TWiLightMenu/extras/config.jar.ini
```

Configuration:

```ini
[LAUNCHER]
HANDLER=direct
LAUNCHER_PATH=/_nds/TWiLightMenu/emulators/pstro_launcher.nds
ICON=unk
BANNER_PATH=/_nds/TWiLightMenu/extras/pstros_java.png
ARG=%PATH%
EXTRA_ARGS=
BOOST_CPU=1
BOOST_VRAM=-1
DS_MODE=0
DATA_DIRS=
RESOLVE=sd-first
NTR_SD_RELAUNCH=1
LIST_IF=
ADDON=base
```

`ARG=%PATH%` tells TWiLight Menu++ to pass the **actual path of the selected JAR file** to PSTROS.

No fixed game filename is required.

For example, all of these names are supported:

```text
Diamond Rush.jar
Doom RPG.jar
game.jar
My Game 2009.jar
ABC.JAR
```

## 4. Install the Java icon

Copy:

```text
pstros_java.png
```

to:

```text
/_nds/TWiLightMenu/extras/
```

Final path:

```text
/_nds/TWiLightMenu/extras/pstros_java.png
```

This image is used as the common icon for `.jar` files.

## 5. Copy your Java games

JAR files can be stored in any suitable folder on the SD card.

For example:

```text
/roms/j2me/
```

Example SD card layout:

```text
SD:/
├─ roms/
│  └─ j2me/
│     ├─ Diamond Rush.jar
│     ├─ Doom RPG.jar
│     └─ Prince of Persia.jar
│
└─ _nds/
   └─ TWiLightMenu/
      ├─ emulators/
      │  └─ pstro_launcher.nds
      │
      └─ extras/
         ├─ config.jar.ini
         └─ pstros_java.png
```

## 6. Launch a game

Open TWiLight Menu++ and browse to the folder containing your Java games.

Files matching:

```text
*.jar
```

should appear directly in the TWiLight Menu++ file browser using the Java icon.

Select a game and press **A**.

Launch flow:

```text
Game.jar
   ↓
TWiLight Menu++
   ↓
pstro_launcher.nds
   ↓
ARGV: path to Game.jar
   ↓
PSTROS
   ↓
Java game
```

There is no need to create a separate `.argv` file for every game, and users can keep any JAR filename they want.

## Troubleshooting: JAR files do not appear

Check the following:

1. You are using a **TWiLight Menu++ Nightly build**, not v27.24.1 Stable.
2. This file actually exists:

```text
/_nds/TWiLightMenu/emulators/pstro_launcher.nds
```

3. This file exists:

```text
/_nds/TWiLightMenu/extras/config.jar.ini
```

4. `LAUNCHER_PATH` inside `config.jar.ini` exactly matches the location of `pstro_launcher.nds`.
5. The game has a `.jar` extension.

TWiLight Menu++ may completely hide the `.jar` extension if the configured launcher does not exist on the SD card.