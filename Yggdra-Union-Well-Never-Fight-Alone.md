# Yggdra Union - We'll Never Fight Alone

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BYUP-r0-877fee2af8bd72ff.html)** · **[Save Format Map](Yggdra-Union-Well-Never-Fight-Alone-Save-map)**

- **Full Release Title:** Yggdra Union - We'll Never Fight Alone (Europe)
- **Game Code / Family:** `BYUP` / `BYU`
- **Release Key:** `BYUP-r0-877fee2af8bd72ff`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BYUP-r0-877fee2af8bd72ff-boot.png) ![Loaded](screenshots/BYUP-r0-877fee2af8bd72ff-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Yggdra Union - We'll Never Fight Alone Save Map](Yggdra-Union-Well-Never-Fight-Alone-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yggdra-union-well-never-fight-alone/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x24) (`10` ASCII strings · `14` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `5` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `187` ROM pointer tables (`≥32` entries, `57` `≥200`) · `343` relative `u32` TOCs · `452` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1ffce6`, `0x200ed4`, `0x201ec8`, `0x20d3b8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
