# Tekken Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATKE-r0-09fc5ec1649ec162.html)** · **[Save Format Map](Tekken-Advance-Save-map)**

- **Full Release Title:** Tekken Advance (USA)
- **Game Code / Family:** `ATKE` / `ATK`
- **Release Key:** `ATKE-r0-09fc5ec1649ec162`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ATKE-r0-09fc5ec1649ec162-boot.png) ![Loaded](screenshots/ATKE-r0-09fc5ec1649ec162-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tekken Advance Save Map](Tekken-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tekken-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`247` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `13` · RLE `0x14/15`: `27`
- **Scene & Packaging Footprint:** `33` ROM pointer tables (`≥32` entries, `5` `≥200`) · `3` relative `u32` TOCs · `208` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00693c`, `0x0069fc`, `0x006b4c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x006b78`, `0x006c78`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06f1f4`, `0x0d43d6`, `0x103ee2`, `0x1263d2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
