# Wario Land 4

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AWAE-r0-d16c7bf6e62bb840.html)** · **[Save Format Map](Wario-Land-4-Save-map)**

- **Full Release Title:** Wario Land 4 (USA, Europe)
- **Game Code / Family:** `AWAE` / `AWA`
- **Release Key:** `AWAE-r0-d16c7bf6e62bb840`
- **Engine / SDK Community:** `comm-047`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Wario Land 4 Save Map](Wario-Land-4-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/wario-land-4/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `9` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`17` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `9` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `129` ROM pointer tables (`≥32` entries, `3` `≥200`) · `35` relative `u32` TOCs · `476` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x109e30`, `0x159442`, `0x15c59c`, `0x1f5976`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
