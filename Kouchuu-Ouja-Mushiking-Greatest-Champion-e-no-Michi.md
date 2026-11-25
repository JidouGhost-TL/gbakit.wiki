# Kouchuu Ouja Mushiking - Greatest Champion e no Michi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BK6J-r0-44e5793ffd95dd17.html)** · **[Save Format Map](Kouchuu-Ouja-Mushiking-Greatest-Champion-e-no-Michi-Save-map)**

- **Full Release Title:** Kouchuu Ouja Mushiking - Greatest Champion e no Michi (Japan)
- **Game Code / Family:** `BK6J` / `BK6`
- **Release Key:** `BK6J-r0-44e5793ffd95dd17`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BK6J-r0-44e5793ffd95dd17-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kouchuu Ouja Mushiking - Greatest Champion e no Michi Save Map](Kouchuu-Ouja-Mushiking-Greatest-Champion-e-no-Michi-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/kouchuu-ouja-mushiking-greatest-champion-e-no-michi/kouchuu-ouja-mushiking-greatest-champion-e-no-michi.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kouchuu-ouja-mushiking-greatest-champion-e-no-michi/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `7` · **Caller Chains:** `0` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `12824` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `SRAM_V113`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`177` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `218` ROM pointer tables (`≥32` entries, `69` `≥200`) · `5` relative `u32` TOCs · `183` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Static Password Lookup Table (`static_password_table`)
- **Static Password Table(s):** `0x381a7c`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002238`, `0x00227c`, `0x0024d0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0025e8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x5138ac`, `0x51fcc0`, `0x557932`, `0x566088` · ARM SWI 0x25 (`0xEF000025`): `0x819a24`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
