# Serious Sam Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AENE-r0-e35b4ec9b8df2631.html)**

- **Full Release Title:** Serious Sam Advance (USA) (En,Fr,De)
- **Game Code / Family:** `AENE` / `AEN`
- **Release Key:** `AENE-r0-e35b4ec9b8df2631`
- **Engine / SDK Community:** `comm-044`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AENE-r0-e35b4ec9b8df2631-boot.png) ![Live VRAM Tiles](screenshots/AENE-r0-e35b4ec9b8df2631-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `53` · RLE (`0x30`): `4` · Compressed Pointer Tables: `2` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `1200` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/7` · PRAM ROM matches: `2/2`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x014d8c`, `0x014da8`, `0x014e14` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0151c0`, `0x015218`, `0x015340`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ad782`, `0x0b1382`, `0x3fa0dc`, `0x483906`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
