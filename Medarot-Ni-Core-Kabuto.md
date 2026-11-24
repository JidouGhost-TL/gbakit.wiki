# Medarot Ni Core - Kabuto

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5KJ-r0-4a54c1fe753e1fe8.html)**

- **Full Release Title:** Medarot Ni Core - Kabuto (Japan)
- **Game Code / Family:** `A5KJ` / `A5K`
- **Release Key:** `A5KJ-r0-4a54c1fe753e1fe8`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A5KJ-r0-4a54c1fe753e1fe8-boot.png) ![Live VRAM Tiles](screenshots/A5KJ-r0-4a54c1fe753e1fe8-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2035` · RLE (`0x30`): `0` · Compressed Pointer Tables: `47` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1099` non-zero tiles · `21` active palettes · VRAM ROM matches: `0/141` · PRAM ROM matches: `1/3`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `43` · LZ77 `0x11/12`: `41` · Huffman `0x13`: `20` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `112` ROM pointer tables (`≥32` entries, `40` `≥200`) · `0` relative `u32` TOCs · `160` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002168`, `0x0021e4`, `0x00220c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002518`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1438d6`, `0x14f2ae`, `0x29f0cc`, `0x385b74`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
