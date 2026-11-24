# Koukou Juken Advance Series Eitango Hen - 2000 Words Shuuroku

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A52J-r0-f6f06dd3e06b749b.html)** · **[Save Format Map](Koukou-Juken-Advance-Series-Eitango-Hen-2000-Words-Shuuroku-Save-map)**

- **Full Release Title:** Koukou Juken Advance Series Eitango Hen - 2000 Words Shuuroku (Japan)
- **Game Code / Family:** `A52J` / `A52`
- **Release Key:** `A52J-r0-f6f06dd3e06b749b`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A52J-r0-f6f06dd3e06b749b-boot.png) ![Loaded](screenshots/A52J-r0-f6f06dd3e06b749b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Koukou Juken Advance Series Eitango Hen - 2000 Words Shuuroku Save Map](Koukou-Juken-Advance-Series-Eitango-Hen-2000-Words-Shuuroku-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/koukou-juken-advance-series-eitango-hen-2000-words-shuuroku/koukou-juken-advance-series-eitango-hen-2000-words-shuuroku.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/koukou-juken-advance-series-eitango-hen-2000-words-shuuroku/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,645` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `4` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `112` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1a9216`, `0x1bd2c6`, `0x27e892`, `0x27eb44`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
