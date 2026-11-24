# Tom Clancy's Rainbow Six - Rogue Spear

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AR6E-r0-4bc38c2edb9cae07.html)** · **[Save Format Map](Tom-Clancys-Rainbow-Six-Rogue-Spear-Save-map)**

- **Full Release Title:** Tom Clancy's Rainbow Six - Rogue Spear (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `AR6E` / `AR6`
- **Release Key:** `AR6E-r0-4bc38c2edb9cae07`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AR6E-r0-4bc38c2edb9cae07-boot.png) ![Loaded](screenshots/AR6E-r0-4bc38c2edb9cae07-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tom Clancy's Rainbow Six - Rogue Spear Save Map](Tom-Clancys-Rainbow-Six-Rogue-Spear-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/tom-clancys-rainbow-six-rogue-spear/tom-clancys-rainbow-six-rogue-spear.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tom-clancys-rainbow-six-rogue-spear/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `50` · **Caller Chains:** `5` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,673` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `12` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `35` ROM pointer tables (`≥32` entries, `0` `≥200`) · `28` relative `u32` TOCs · `323` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x057bc0`, `0x057d42`, `0x0b573c`, `0x0b5c60`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
