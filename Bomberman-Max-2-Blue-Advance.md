# Bomberman Max 2 - Blue Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMHE-r0-e7ab828cda726d11.html)**

- **Full Release Title:** Bomberman Max 2 - Blue Advance (USA)
- **Game Code / Family:** `AMHE` / `AMH`
- **Release Key:** `AMHE-r0-e7ab828cda726d11`
- **Engine / SDK Community:** `comm-079`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Live VRAM Tiles](screenshots/AMHE-r0-e7ab828cda726d11-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `386` · RLE (`0x30`): `0` · Compressed Pointer Tables: `7` · SDK Save Tags: `EEPROM_V121`
- **Live mGBA VRAM/PRAM Probe (600f):** `1243` non-zero tiles · `16` active palettes · VRAM ROM matches: `31/155` · PRAM ROM matches: `1/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x25) (`1` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `2` `≥200`) · `25` relative `u32` TOCs · `449` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000bb4`, `0x000e08`, `0x000e64` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000f24`, `0x000f88`, `0x000ff4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x073648`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x067416`, `0x195304`, `0x285c8a`, `0x2abbd8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
