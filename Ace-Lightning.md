# Ace Lightning

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALXP-r0-ed65e2d655c61691.html)** · **[Save Format Map](Ace-Lightning-Save-map)**

- **Full Release Title:** Ace Lightning (Europe)
- **Game Code / Family:** `ALXP` / `ALX`
- **Release Key:** `ALXP-r0-ed65e2d655c61691`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ALXP-r0-ed65e2d655c61691-boot.png) ![Loaded](screenshots/ALXP-r0-ed65e2d655c61691-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ace Lightning Save Map](Ace-Lightning-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ace-lightning/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `22` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`19` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `7` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `2` ROM pointer tables (`≥32` entries, `0` `≥200`) · `3` relative `u32` TOCs · `399` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3a111a`, `0x3d7514`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
