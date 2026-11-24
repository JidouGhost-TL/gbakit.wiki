# Nakayoshi Pet Advance Series 2 - Kawaii Koinu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AI7J-r0-f55495208f82a349.html)** · **[Save Format Map](Nakayoshi-Pet-Advance-Series-2-Kawaii-Koinu-Save-map)**

- **Full Release Title:** Nakayoshi Pet Advance Series 2 - Kawaii Koinu (Japan)
- **Game Code / Family:** `AI7J` / `AI7`
- **Release Key:** `AI7J-r0-f55495208f82a349`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AI7J-r0-f55495208f82a349-boot.png) ![Loaded](screenshots/AI7J-r0-f55495208f82a349-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Nakayoshi Pet Advance Series 2 - Kawaii Koinu Save Map](Nakayoshi-Pet-Advance-Series-2-Kawaii-Koinu-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/nakayoshi-pet-advance-series-2-kawaii-koinu/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `33` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `39` ROM pointer tables (`≥32` entries, `5` `≥200`) · `0` relative `u32` TOCs · `220` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00149c`, `0x001500`, `0x00152c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00189c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
