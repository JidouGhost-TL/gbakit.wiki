# Rayman - Hoodlums' Revenge

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRYP-r0-7669b9f2630d5eca.html)** · **[Save Format Map](Rayman-Hoodlums-Revenge-Save-map)**

- **Full Release Title:** Rayman - Hoodlums' Revenge (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BRYP` / `BRY`
- **Release Key:** `BRYP-r0-7669b9f2630d5eca`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BRYP-r0-7669b9f2630d5eca-boot.png) ![Loaded](screenshots/BRYP-r0-7669b9f2630d5eca-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Rayman - Hoodlums' Revenge Save Map](Rayman-Hoodlums-Revenge-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/rayman-hoodlums-revenge/rayman-hoodlums-revenge.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/rayman-hoodlums-revenge/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `21` · **Caller Chains:** `6` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`28` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `8` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `2` `≥200`) · `5` relative `u32` TOCs · `224` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x079c3e`, `0x09dc7a`, `0x0be5e0`, `0x0d966a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
