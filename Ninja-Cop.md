# Ninja Cop

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ANXP-r0-19e05f6bd29aef78.html)** · **[Save Format Map](Ninja-Cop-Save-map)**

- **Full Release Title:** Ninja Cop (Europe)
- **Game Code / Family:** `ANXP` / `ANX`
- **Release Key:** `ANXP-r0-19e05f6bd29aef78`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ANXP-r0-19e05f6bd29aef78-boot.png) ![Loaded](screenshots/ANXP-r0-19e05f6bd29aef78-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ninja Cop Save Map](Ninja-Cop-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ninja-cop/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`1` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `18` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `2` `≥200`) · `2` relative `u32` TOCs · `118` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x35ed9c`, `0x38bb3e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
