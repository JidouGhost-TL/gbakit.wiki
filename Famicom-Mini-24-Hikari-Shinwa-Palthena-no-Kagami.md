# Famicom Mini 24 - Hikari Shinwa - Palthena no Kagami

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FPTJ-r0-7a2118c605713898.html)** · **[Save Format Map](Famicom-Mini-24-Hikari-Shinwa-Palthena-no-Kagami-Save-map)**

- **Full Release Title:** Famicom Mini 24 - Hikari Shinwa - Palthena no Kagami (Japan)
- **Game Code / Family:** `FPTJ` / `FPT`
- **Release Key:** `FPTJ-r0-7a2118c605713898`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FPTJ-r0-7a2118c605713898-boot.png) ![Loaded](screenshots/FPTJ-r0-7a2118c605713898-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 24 - Hikari Shinwa - Palthena no Kagami Save Map](Famicom-Mini-24-Hikari-Shinwa-Palthena-no-Kagami-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-24-hikari-shinwa-palthena-no-kagami/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `25` · LZ77 `0x11/12`: `40` · Huffman `0x13`: `22` · RLE `0x14/15`: `34`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `129` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02ff94`, `0x0313c0`, `0x0355f4`, `0x045b4c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
