# Famicom Mini 22 - Nazo no Murasame Jou

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FNMJ-r0-57bc65f88ce383b3.html)** · **[Save Format Map](Famicom-Mini-22-Nazo-no-Murasame-Jou-Save-map)**

- **Full Release Title:** Famicom Mini 22 - Nazo no Murasame Jou (Japan)
- **Game Code / Family:** `FNMJ` / `FNM`
- **Release Key:** `FNMJ-r0-57bc65f88ce383b3`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FNMJ-r0-57bc65f88ce383b3-boot.png) ![Loaded](screenshots/FNMJ-r0-57bc65f88ce383b3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 22 - Nazo no Murasame Jou Save Map](Famicom-Mini-22-Nazo-no-Murasame-Jou-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-22-nazo-no-murasame-jou/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `33` · LZ77 `0x11/12`: `35` · Huffman `0x13`: `14` · RLE `0x14/15`: `37`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `115` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x00c6b6`, `0x01dc46`, `0x024178`, `0x08ba08`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
