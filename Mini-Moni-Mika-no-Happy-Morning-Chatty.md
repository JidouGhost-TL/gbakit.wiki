# Mini Moni. - Mika no Happy Morning Chatty

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHCJ-r0-07686d054252b4e2.html)** · **[Save Format Map](Mini-Moni-Mika-no-Happy-Morning-Chatty-Save-map)**

- **Full Release Title:** Mini Moni. - Mika no Happy Morning Chatty (Japan)
- **Game Code / Family:** `AHCJ` / `AHC`
- **Release Key:** `AHCJ-r0-07686d054252b4e2`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AHCJ-r0-07686d054252b4e2-boot.png) ![Loaded](screenshots/AHCJ-r0-07686d054252b4e2-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mini Moni. - Mika no Happy Morning Chatty Save Map](Mini-Moni-Mika-no-Happy-Morning-Chatty-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/mini-moni-mika-no-happy-morning-chatty/mini-moni-mika-no-happy-morning-chatty.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mini-moni-mika-no-happy-morning-chatty/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `8` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`68` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `5` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `40` ROM pointer tables (`≥32` entries, `5` `≥200`) · `8` relative `u32` TOCs · `447` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x10cd10`, `0x26ca4c`, `0x62ebfe`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
