# PSTROS NDS LAUCHER BUILD

**Quickly test and run J2ME games directly from the SD card on Nintendo DS/DSi.**

> The project name is intentionally kept as **PSTROS NDS LAUCHER BUILD**.

---

## English

### 1. Introduction

**PSTROS NDS Laucher Build** is a Pstros/KVM launcher designed to quickly run J2ME `.jar` files directly from FAT storage on Nintendo DS and Nintendo DSi.

The launcher is useful for:

- checking whether a game can boot;
- testing Pstros NDS compatibility;
- testing graphics, controls and save support;
- identifying game-specific patches required before creating a standalone ROM.

The launcher does not embed one fixed game inside the ROM. At startup, it scans the SD card and displays the JAR files it finds.

### 2. Intended Use

```text
Copy JAR to SD card
        ↓
Open Pstro Laucher
        ↓
Select a game
        ↓
Run a quick compatibility test
```

The launcher is primarily a **compatibility testing tool**, not an optimized final release for each game.

### 3. Features

- Scans FAT storage for `.jar` files.
- Displays a selectable game list.
- Reads `META-INF/MANIFEST.MF` from each JAR.
- Automatically detects:
  - MIDlet name;
  - main class;
  - basic game metadata.
- Runs JAR files directly from the SD card.
- Supports single-button mappings.
- Supports two-button combo mappings.
- Includes a runtime log tab.
- Supports RMS save data when compatible.
- Uses separate save and key configuration files for each game.

### 4. How to Use

Copy the launcher and J2ME games to the SD card:

```text
SD:/
├── pstro_launcher.nds
├── Game1.jar
├── Game2.jar
└── j2me/
    └── Game3.jar
```

Launch:

```text
pstro_launcher.nds
```

The launcher will scan FAT storage and display the available games.

Game list controls:

```text
UP / DOWN       Select a game
LEFT / RIGHT    Move quickly through the list
A / START       Run the selected game
B               Rescan the SD card
Touch           Touch a game to select it
```
Due to the NDS's 256x192 screen size, stick to games that are 176x208 or smaller

After the game starts, the lower screen changes to the key configuration and log interface.

### 5. Key Configuration

Configurable J2ME keys:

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

The D-pad is fixed:

```text
UP    = 2
LEFT  = 4
RIGHT = 6
DOWN  = 8
```

The `single` tab assigns one Nintendo DS button to one J2ME key.

The `combo` tab assigns a two-button combination to one J2ME key.

Examples:

```text
L + A = 9
R + A = RS
```

Key settings are stored separately for each game.

### 6. Save Support

The launcher supports RMS persistence on FAT storage when the game is compatible with the Pstros RMS backend.

Save files normally use this format:

```text
fat:/<game_name>.sav
```

Examples:

```text
fat:/diamond_rush.sav
fat:/zenonia.sav
```

Important notes:

- J2ME games do not all use RMS in the same way;
- some games include DRM or custom RecordStore logic;
- some games require a game-specific save filter;
- save support may be incomplete in launcher mode;
- save files must not be shared between unrelated games.

The launcher is intended for quick testing. For reliable long-term save support, create a dedicated standalone build.

### 7. No Audio Support

**PSTROS NDS Laucher Build does not support audio.**

Games are launched in muted mode to:

- reduce RAM usage;
- avoid `OutOfMemoryError`;
- avoid converting audio for every JAR on the SD card;
- keep the launcher small and suitable for compatibility testing.

J2ME games commonly use formats such as:

```text
MIDI
AMR
WAV
IMA-ADPCM
```

Nintendo DS cannot directly play all of these formats through the current backend. Music and sound effects must be scanned, converted and embedded separately for each game.

### 8. When Should You Build a Standalone ROM?

After confirming that a game works in the launcher, create a standalone build for a better experience:

- audio support;
- more reliable save handling;
- direct game boot;
- no JAR selection screen;
- custom ROM name and icon;
- fewer FAT JAR loading issues;
- game-specific optimizations.

The standalone build uses this model:

```text
1 J2ME game → 1 .nds ROM
```

Music and sound effects can be converted to native PCM and linked outside the Java heap.

### 9. Build Requirements

- Windows;
- devkitPro;
- devkitARM;
- libnds;
- Calico;
- Python 3.

Required environment variables:

```text
DEVKITPRO
DEVKITARM
```

Build with:

```bat
clean.bat
build.bat
```

### 10. Default ROM Information

```text
ROM name: Pstro Laucher
ROM code: J2DS
ROM file: pstro_launcher.nds
Audio: Not supported
Save: Supported when compatible
```

### 11. Reporting Problems

When reporting a problem, include:

- a photo of the upper screen;
- a photo of the lower screen;
- `last_build.log`;
- the JAR filename;
- the save file when the issue occurs after reopening the game;
- the exact step that causes a freeze or exit.

---

## Project Status / Trạng thái dự án

This project is experimental. J2ME compatibility varies between games.

The launcher is designed for quick testing. For the best gameplay experience, create a dedicated standalone build.
