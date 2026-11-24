# Pro Yakyuu Team o Tsukurou! Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALMJ-r0-333c7d9c7af58255.html)** · **[Save Format Map](Pro-Yakyuu-Team-o-Tsukurou-Advance-Save-map)**

- **Full Release Title:** Pro Yakyuu Team o Tsukurou! Advance (Japan)
- **Game Code / Family:** `ALMJ` / `ALM`
- **Release Key:** `ALMJ-r0-333c7d9c7af58255`
- **Engine / SDK Community:** `comm-077`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ALMJ-r0-333c7d9c7af58255-boot.png) ![Loaded](screenshots/ALMJ-r0-333c7d9c7af58255-loaded.png) ![Live VRAM Tiles](screenshots/ALMJ-r0-333c7d9c7af58255-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pro Yakyuu Team o Tsukurou! Advance Save Map](Pro-Yakyuu-Team-o-Tsukurou-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pro-yakyuu-team-o-tsukurou-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `28737` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `671` non-zero tiles · `16` active palettes · VRAM ROM matches: `3/80` · PRAM ROM matches: `0/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings · `9` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `54` ROM pointer tables (`≥32` entries, `14` `≥200`) · `153` relative `u32` TOCs · `569` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002210`, `0x002248`, `0x0025e4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0025dc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x41ebc2`, `0x650d5c`, `0x6544ac`, `0x7464a0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
