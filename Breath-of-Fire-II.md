# Breath of Fire II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AB2E-r0-ea3b2e4c8d0d8bc9.html)**

- **Full Release Title:** Breath of Fire II (USA)
- **Game Code / Family:** `AB2E` / `AB2`
- **Release Key:** `AB2E-r0-ea3b2e4c8d0d8bc9`
- **Engine / SDK Community:** `comm-067`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AB2E-r0-ea3b2e4c8d0d8bc9-boot.png) ![Live VRAM Tiles](screenshots/AB2E-r0-ea3b2e4c8d0d8bc9-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `23` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `1639` non-zero tiles · `12` active palettes · VRAM ROM matches: `53/221` · PRAM ROM matches: `1/3`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x083464`, `0x0836dc`, `0x0837a8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0836d4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x138ec8`, `0x13a674`, `0x18d998`, `0x22e0aa`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
