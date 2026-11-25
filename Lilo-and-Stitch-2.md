# Lilo & Stitch 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BLSP-r0-b0bec90eb3e3e51b.html)** · **[Save Format Map](Lilo-and-Stitch-2-Save-map)**

- **Full Release Title:** Lilo & Stitch 2 (Europe) (En,Fr,De,Es)
- **Game Code / Family:** `BLSP` / `BLS`
- **Release Key:** `BLSP-r0-b0bec90eb3e3e51b`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Lilo & Stitch 2 Save Map](Lilo-and-Stitch-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lilo-and-stitch-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`20` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `8` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `2` `≥200`) · `328` relative `u32` TOCs · `624` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a5ece`, `0x0bad14`, `0x0e08ac`, `0x0fc618`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
