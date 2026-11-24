# Power Pro Kun Pocket 5

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5PJ-r0-2800f7f7f8762b61.html)**

- **Full Release Title:** Power Pro Kun Pocket 5 (Japan) (Demo) (Kiosk)
- **Game Code / Family:** `A5PJ` / `A5P`
- **Release Key:** `A5PJ-r0-2800f7f7f8762b61`
- **Engine / SDK Community:** `comm-030`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A5PJ-r0-2800f7f7f8762b61-boot.png) ![Loaded](screenshots/A5PJ-r0-2800f7f7f8762b61-loaded.png) ![Live VRAM Tiles](screenshots/A5PJ-r0-2800f7f7f8762b61-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `838` non-zero tiles · `11` active palettes · VRAM ROM matches: `0/101` · PRAM ROM matches: `0/2`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005870`, `0x005894`, `0x0058f4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005d68`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x769f1c`, `0x7ad60e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
