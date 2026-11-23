# Doraemon - Dokodemo Walker

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADPJ-r0-0b346b4e13f1f649.html)**

- **Full Release Title:** Doraemon - Dokodemo Walker (Japan)
- **Game Code / Family:** `ADPJ` / `ADP`
- **Release Key:** `ADPJ-r0-0b346b4e13f1f649`
- **Engine / SDK Community:** `comm-054`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/ADPJ-r0-0b346b4e13f1f649-boot.png) ![Live VRAM Tiles](screenshots/ADPJ-r0-0b346b4e13f1f649-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1217` non-zero tiles · `12` active palettes · VRAM ROM matches: `144/157` · PRAM ROM matches: `1/2`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x029c94`, `0x029d10`, `0x029d3c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02a0a0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ab0a6`, `0x114fb4`, `0x115418`, `0x12a4ca`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
