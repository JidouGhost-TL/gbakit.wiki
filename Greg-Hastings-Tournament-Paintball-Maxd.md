# Greg Hastings' Tournament Paintball Max'd

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BGQE-r0-10c3c34fc8b02a4c.html)** · **[Save Format Map](Greg-Hastings-Tournament-Paintball-Maxd-Save-map)**

- **Full Release Title:** Greg Hastings' Tournament Paintball Max'd (USA)
- **Game Code / Family:** `BGQE` / `BGQ`
- **Release Key:** `BGQE-r0-10c3c34fc8b02a4c`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BGQE-r0-10c3c34fc8b02a4c-boot.png) ![Loaded](screenshots/BGQE-r0-10c3c34fc8b02a4c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Greg Hastings' Tournament Paintball Max'd Save Map](Greg-Hastings-Tournament-Paintball-Maxd-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/greg-hastings-tournament-paintball-maxd/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Minimal / tile-graphic UI text (`29` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `1` `≥200`) · `6` relative `u32` TOCs · `158` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4ace06`, `0x881230`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
