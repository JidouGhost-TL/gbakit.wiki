# Koukou Juken Advance Series Eijukugo Hen - 650 Phrases Shuuroku

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A53J-r0-dc4910c1b755827b.html)** · **[Save Format Map](Koukou-Juken-Advance-Series-Eijukugo-Hen-650-Phrases-Shuuroku-Save-map)**

- **Full Release Title:** Koukou Juken Advance Series Eijukugo Hen - 650 Phrases Shuuroku (Japan)
- **Game Code / Family:** `A53J` / `A53`
- **Release Key:** `A53J-r0-dc4910c1b755827b`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A53J-r0-dc4910c1b755827b-boot.png) ![Loaded](screenshots/A53J-r0-dc4910c1b755827b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Koukou Juken Advance Series Eijukugo Hen - 650 Phrases Shuuroku Save Map](Koukou-Juken-Advance-Series-Eijukugo-Hen-650-Phrases-Shuuroku-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/koukou-juken-advance-series-eijukugo-hen-650-phrases-shuuroku/koukou-juken-advance-series-eijukugo-hen-650-phrases-shuuroku.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/koukou-juken-advance-series-eijukugo-hen-650-phrases-shuuroku/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `5` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`767` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `5` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `49` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x085e72`, `0x088ebc`, `0x09d6b0`, `0x10dcec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
