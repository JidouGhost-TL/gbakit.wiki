# Tom Clancy's Splinter Cell - Pandora Tomorrow

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSLP-r0-a658f95371c3e52d.html)** · **[Save Format Map](Tom-Clancys-Splinter-Cell-Pandora-Tomorrow-Save-map)**

- **Full Release Title:** Tom Clancy's Splinter Cell - Pandora Tomorrow (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BSLP` / `BSL`
- **Release Key:** `BSLP-r0-a658f95371c3e52d`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BSLP-r0-a658f95371c3e52d-boot.png) ![Loaded](screenshots/BSLP-r0-a658f95371c3e52d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tom Clancy's Splinter Cell - Pandora Tomorrow Save Map](Tom-Clancys-Splinter-Cell-Pandora-Tomorrow-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tom-clancys-splinter-cell-pandora-tomorrow/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`3` ASCII strings · `27` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `54` · Huffman `0x13`: `11` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `68` ROM pointer tables (`≥32` entries, `4` `≥200`) · `30` relative `u32` TOCs · `247` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11a73e`, `0x1901de`, `0x1c7160`, `0x4a0e52`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
