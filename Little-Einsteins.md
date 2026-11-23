# Little Einsteins

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BEIE-r0-b2d41d3f6d9adbe5.html)**

- **Full Release Title:** Little Einsteins (USA)
- **Game Code / Family:** `BEIE` / `BEI`
- **Release Key:** `BEIE-r0-b2d41d3f6d9adbe5`
- **Engine / SDK Community:** `comm-089`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BEIE-r0-b2d41d3f6d9adbe5-boot.png) ![Live VRAM Tiles](screenshots/BEIE-r0-b2d41d3f6d9adbe5-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `885` non-zero tiles · `14` active palettes · VRAM ROM matches: `0/99` · PRAM ROM matches: `1/2`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x058a28`, `0x058abc`, `0x058b2c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x058a24`, `0x7bc9e4`, `0x7bcc18`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x384188`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x063a74`, `0x0cbbc0`, `0x0d4bb2`, `0x12fa8a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
