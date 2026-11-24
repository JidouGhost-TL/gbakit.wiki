# Tennis Masters Series 2003

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AT8P-r0-1b1a341e910ed6b8.html)** · **[Save Format Map](Tennis-Masters-Series-2003-Save-map)**

- **Full Release Title:** Tennis Masters Series 2003 (Europe) (En,Fr,De,Es,It,Pt)
- **Game Code / Family:** `AT8P` / `AT8`
- **Release Key:** `AT8P-r0-1b1a341e910ed6b8`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AT8P-r0-1b1a341e910ed6b8-boot.png) ![Loaded](screenshots/AT8P-r0-1b1a341e910ed6b8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tennis Masters Series 2003 Save Map](Tennis-Masters-Series-2003-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tennis-masters-series-2003/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `17` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `0` `≥200`) · `9` relative `u32` TOCs · `158` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01e738`, `0x01e900`, `0x01ec00` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01e640`, `0x01e748`, `0x01e910`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x027cd4`, `0x02a974`, `0x0bc010`, `0x11a002`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
