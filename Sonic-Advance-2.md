# Sonic Advance 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2NE-r0-f2b7a3329401a027.html)**

- **Full Release Title:** Sonic Advance 2 (USA) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `A2NE` / `A2N`
- **Release Key:** `A2NE-r0-f2b7a3329401a027`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/A2NE-r0-f2b7a3329401a027-boot.png) ![Live VRAM Tiles](screenshots/A2NE-r0-f2b7a3329401a027-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `14` · RLE (`0x30`): `41` · Compressed Pointer Tables: `3` · SDK Save Tags: `FLASH512_V130`
- **Live mGBA VRAM/PRAM Probe (600f):** `49` non-zero tiles · `8` active palettes · VRAM ROM matches: `1/6` · PRAM ROM matches: `0/1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000440`, `0x0007d0`, `0x000850` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00094c`, `0x0009b0`, `0x000a20`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x09712a`, `0xb31e88`, `0xc2c402`, `0xc3406a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
