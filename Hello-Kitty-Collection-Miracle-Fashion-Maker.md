# Hello Kitty Collection - Miracle Fashion Maker

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKTJ-r0-6f3d81ae707aa797.html)**

- **Full Release Title:** Hello Kitty Collection - Miracle Fashion Maker (Japan)
- **Game Code / Family:** `AKTJ` / `AKT`
- **Release Key:** `AKTJ-r0-6f3d81ae707aa797`
- **Engine / SDK Community:** `comm-027`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AKTJ-r0-6f3d81ae707aa797-boot.png) ![Live VRAM Tiles](screenshots/AKTJ-r0-6f3d81ae707aa797-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1209` · RLE (`0x30`): `0` · Compressed Pointer Tables: `8` · SDK Save Tags: `EEPROM_V121`
- **Live mGBA VRAM/PRAM Probe (600f):** `1077` non-zero tiles · `31` active palettes · VRAM ROM matches: `0/36` · PRAM ROM matches: `4/4`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x4fe390`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x4fe3d0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c4924`, `0x119140`, `0x30b628`, `0x339b74`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
