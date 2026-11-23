# WTA Tour Tennis Pocket

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ACIJ-r0-8d28cc42c7637731.html)**

- **Full Release Title:** WTA Tour Tennis Pocket (Japan)
- **Game Code / Family:** `ACIJ` / `ACI`
- **Release Key:** `ACIJ-r0-8d28cc42c7637731`
- **Engine / SDK Community:** `comm-069`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ACIJ-r0-8d28cc42c7637731-boot.png) ![Live VRAM Tiles](screenshots/ACIJ-r0-8d28cc42c7637731-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `172` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `777` non-zero tiles · `6` active palettes · VRAM ROM matches: `0/99` · PRAM ROM matches: `0/1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004f8c`, `0x004ff0`, `0x005014` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005458`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0753ee`, `0x271d8a`, `0x46d302`, `0x49244e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
