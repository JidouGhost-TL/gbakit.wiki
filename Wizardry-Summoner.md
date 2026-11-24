# Wizardry Summoner

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AWZJ-r0-73f6dba7fe8b4614.html)** · **[Save Format Map](Wizardry-Summoner-Save-map)**

- **Full Release Title:** Wizardry Summoner (Japan)
- **Game Code / Family:** `AWZJ` / `AWZ`
- **Release Key:** `AWZJ-r0-73f6dba7fe8b4614`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Wizardry Summoner Save Map](Wizardry-Summoner-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/wizardry-summoner/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`5` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `44` ROM pointer tables (`≥32` entries, `2` `≥200`) · `2` relative `u32` TOCs · `327` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03d214`, `0x03d290`, `0x03d2bc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03d634`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
