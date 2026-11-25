# Tennis no Ouji-sama 2003 - Cool Blue

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A9LJ-r0-c23eaba28241fc2d.html)** · **[Save Format Map](Tennis-no-Ouji-sama-2003-Cool-Blue-Save-map)**

- **Full Release Title:** Tennis no Ouji-sama 2003 - Cool Blue (Japan)
- **Game Code / Family:** `A9LJ` / `A9L`
- **Release Key:** `A9LJ-r0-c23eaba28241fc2d`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A9LJ-r0-c23eaba28241fc2d-boot.png) ![Loaded](screenshots/A9LJ-r0-c23eaba28241fc2d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tennis no Ouji-sama 2003 - Cool Blue Save Map](Tennis-no-Ouji-sama-2003-Cool-Blue-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tennis-no-ouji-sama-2003-cool-blue/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `161` · RLE (`0x30`): `0` · Compressed Pointer Tables: `5` · SDK Save Tags: `SRAM_F_V102`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`14` ASCII strings · `9` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `4` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `40` ROM pointer tables (`≥32` entries, `2` `≥200`) · `5` relative `u32` TOCs · `252` OAM metasprite hits · FourCC archives: `KCEJ`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x516cc0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000670`, `0x0006f0`, `0x00071c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000bc4`, `0x022924`, `0x029e70`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0313c8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x032848`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0dcc1e`, `0x2a5d1e`, `0x2aa708`, `0x917cd6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
