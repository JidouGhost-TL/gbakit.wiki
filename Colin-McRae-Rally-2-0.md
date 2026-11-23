# Colin McRae Rally 2.0

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ACME-r0-6fc48562ddfdc329.html)**

- **Full Release Title:** Colin McRae Rally 2.0 (USA) (En,Fr,De)
- **Game Code / Family:** `ACME` / `ACM`
- **Release Key:** `ACME-r0-6fc48562ddfdc329`
- **Engine / SDK Community:** `comm-070`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ACME-r0-6fc48562ddfdc329-boot.png) ![Live VRAM Tiles](screenshots/ACME-r0-6fc48562ddfdc329-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `203` · RLE (`0x30`): `4` · Compressed Pointer Tables: `5` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1110` non-zero tiles · `8` active palettes · VRAM ROM matches: `0/142` · PRAM ROM matches: `0/1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0014c4`, `0x001544`, `0x0017fc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0015c0`, `0x001624`, `0x001694`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x10b8ba`, `0x110b4c`, `0x1407ee`, `0x1a30c6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
