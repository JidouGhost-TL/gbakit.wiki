# Space Channel 5 - Ulala's Cosmic Attack

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5UE-r0-ea7e406448697ea3.html)**

- **Full Release Title:** Space Channel 5 - Ulala's Cosmic Attack (USA)
- **Game Code / Family:** `A5UE` / `A5U`
- **Release Key:** `A5UE-r0-ea7e406448697ea3`
- **Engine / SDK Community:** `comm-061`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A5UE-r0-ea7e406448697ea3-boot.png) ![Live VRAM Tiles](screenshots/A5UE-r0-ea7e406448697ea3-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `181` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `385` non-zero tiles · `1` active palettes · VRAM ROM matches: `0/47` · PRAM ROM matches: `0/1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001bbc`, `0x001c6c`, `0x001c98` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002038`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c29e8`, `0x16b640`, `0x180554`, `0x1d026e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
