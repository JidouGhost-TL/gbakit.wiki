# Whistle! - Dai-37-kai Tokyo-to Chuugakkou Sougou Taiiku Soccer Taikai

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A73J-r0-366a001eb6ec8273.html)** · **[Save Format Map](Whistle-Dai-37-kai-Tokyo-to-Chuugakkou-Sougou-Taiiku-Soccer-Taikai-Save-map)**

- **Full Release Title:** Whistle! - Dai-37-kai Tokyo-to Chuugakkou Sougou Taiiku Soccer Taikai (Japan)
- **Game Code / Family:** `A73J` / `A73`
- **Release Key:** `A73J-r0-366a001eb6ec8273`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A73J-r0-366a001eb6ec8273-boot.png) ![Loaded](screenshots/A73J-r0-366a001eb6ec8273-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Whistle! - Dai-37-kai Tokyo-to Chuugakkou Sougou Taiiku Soccer Taikai Save Map](Whistle-Dai-37-kai-Tokyo-to-Chuugakkou-Sougou-Taiiku-Soccer-Taikai-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/whistle-dai-37-kai-tokyo-to-chuugakkou-sougou-taiiku-soccer-taikai/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1705` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `SRAM_V113`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`5` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `7` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `237` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x073ce4`, `0x0ec862`, `0x14f0ba`, `0x16ad26`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
