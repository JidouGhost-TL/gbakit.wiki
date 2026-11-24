# Franklin's Great Adventures

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFLP-r0-66bfba421512e879.html)** · **[Save Format Map](Franklins-Great-Adventures-Save-map)**

- **Full Release Title:** Franklin's Great Adventures (Europe) (En,Fr,De,Es,It,Nl,Pt,Da)
- **Game Code / Family:** `BFLP` / `BFL`
- **Release Key:** `BFLP-r0-66bfba421512e879`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BFLP-r0-66bfba421512e879-boot.png) ![Loaded](screenshots/BFLP-r0-66bfba421512e879-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Franklin's Great Adventures Save Map](Franklins-Great-Adventures-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/franklins-great-adventures/franklins-great-adventures.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/franklins-great-adventures/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,909` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `4` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `317` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c1d60`, `0x1051ae`, `0x1b1d28`, `0x20a5c8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
