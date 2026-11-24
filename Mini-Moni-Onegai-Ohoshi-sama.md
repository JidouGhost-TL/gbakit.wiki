# Mini Moni. - Onegai Ohoshi-sama!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AOHJ-r0-c075e7b12184a5ce.html)**

- **Full Release Title:** Mini Moni. - Onegai Ohoshi-sama! (Japan)
- **Game Code / Family:** `AOHJ` / `AOH`
- **Release Key:** `AOHJ-r0-c075e7b12184a5ce`
- **Engine / SDK Community:** `comm-080`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AOHJ-r0-c075e7b12184a5ce-boot.png) ![Live VRAM Tiles](screenshots/AOHJ-r0-c075e7b12184a5ce-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `822` non-zero tiles · `25` active palettes · VRAM ROM matches: `103/103` · PRAM ROM matches: `3/3`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`26` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `7` · RLE `0x14/15`: `27`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `1` `≥200`) · `12` relative `u32` TOCs · `318` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000344`, `0x000948`, `0x0009e8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001850`, `0x0019f4`, `0x001b6c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0e45da`, `0x0e9d12`, `0x10e0fa`, `0x10ece6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
