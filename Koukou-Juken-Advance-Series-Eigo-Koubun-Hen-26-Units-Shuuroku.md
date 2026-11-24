# Koukou Juken Advance Series Eigo Koubun Hen - 26 Units Shuuroku

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A54J-r0-1748dfd31d20fd1b.html)** · **[Save Format Map](Koukou-Juken-Advance-Series-Eigo-Koubun-Hen-26-Units-Shuuroku-Save-map)**

- **Full Release Title:** Koukou Juken Advance Series Eigo Koubun Hen - 26 Units Shuuroku (Japan)
- **Game Code / Family:** `A54J` / `A54`
- **Release Key:** `A54J-r0-1748dfd31d20fd1b`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A54J-r0-1748dfd31d20fd1b-boot.png) ![Loaded](screenshots/A54J-r0-1748dfd31d20fd1b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Koukou Juken Advance Series Eigo Koubun Hen - 26 Units Shuuroku Save Map](Koukou-Juken-Advance-Series-Eigo-Koubun-Hen-26-Units-Shuuroku-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/koukou-juken-advance-series-eigo-koubun-hen-26-units-shuuroku/koukou-juken-advance-series-eigo-koubun-hen-26-units-shuuroku.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/koukou-juken-advance-series-eigo-koubun-hen-26-units-shuuroku/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `6` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`275` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `13` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `64` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x16b378`, `0x16fef2`, `0x170c3c`, `0x170cb6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
