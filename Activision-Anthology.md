# Activision Anthology

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BAVE-r0-3848b99ff114cde1.html)** · **[Save Format Map](Activision-Anthology-Save-map)**

- **Full Release Title:** Activision Anthology (USA)
- **Game Code / Family:** `BAVE` / `BAV`
- **Release Key:** `BAVE-r0-3848b99ff114cde1`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BAVE-r0-3848b99ff114cde1-boot.png) ![Loaded](screenshots/BAVE-r0-3848b99ff114cde1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Activision Anthology Save Map](Activision-Anthology-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/activision-anthology/activision-anthology.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/activision-anthology/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `363` · RLE (`0x30`): `0` · Compressed Pointer Tables: `46` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`5,747` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `2` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `70` ROM pointer tables (`≥32` entries, `6` `≥200`) · `68` relative `u32` TOCs · `113` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x008e5c`, `0x016f24`, `0x016fa4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x017020`, `0x017084`, `0x0170f4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11115a`, `0x12179e`, `0x16bcb4`, `0x16bfd2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
