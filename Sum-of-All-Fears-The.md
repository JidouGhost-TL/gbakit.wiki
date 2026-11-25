# Sum of All Fears, The

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AA6E-r0-0a1b8862cf09f264.html)** · **[Save Format Map](Sum-of-All-Fears-The-Save-map)**

- **Full Release Title:** Sum of All Fears, The (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `AA6E` / `AA6`
- **Release Key:** `AA6E-r0-0a1b8862cf09f264`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AA6E-r0-0a1b8862cf09f264-boot.png) ![Loaded](screenshots/AA6E-r0-0a1b8862cf09f264-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sum of All Fears, The Save Map](Sum-of-All-Fears-The-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sum-of-all-fears-the/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`805` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `11` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `0` `≥200`) · `26` relative `u32` TOCs · `336` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x5b298c`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05c5bc`, `0x05c73e`, `0x0ba138`, `0x0ba65c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
