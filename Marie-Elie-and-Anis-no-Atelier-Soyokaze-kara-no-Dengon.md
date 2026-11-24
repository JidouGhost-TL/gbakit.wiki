# Marie, Elie & Anis no Atelier - Soyokaze kara no Dengon

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ANSJ-r0-b3324c9026ea88d3.html)** · **[Save Format Map](Marie-Elie-and-Anis-no-Atelier-Soyokaze-kara-no-Dengon-Save-map)**

- **Full Release Title:** Marie, Elie & Anis no Atelier - Soyokaze kara no Dengon (Japan)
- **Game Code / Family:** `ANSJ` / `ANS`
- **Release Key:** `ANSJ-r0-b3324c9026ea88d3`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/ANSJ-r0-b3324c9026ea88d3-boot.png) ![Loaded](screenshots/ANSJ-r0-b3324c9026ea88d3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Marie, Elie & Anis no Atelier - Soyokaze kara no Dengon Save Map](Marie-Elie-and-Anis-no-Atelier-Soyokaze-kara-no-Dengon-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/marie-elie-and-anis-no-atelier-soyokaze-kara-no-dengon/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`14` ASCII strings · `36` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `1` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `38` ROM pointer tables (`≥32` entries, `6` `≥200`) · `66` relative `u32` TOCs · `233` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x078c28`, `0x347bbe`, `0x54e3ec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
