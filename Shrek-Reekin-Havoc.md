# Shrek - Reekin' Havoc

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AOIE-r0-55158d0a74d6ec54.html)** · **[Save Format Map](Shrek-Reekin-Havoc-Save-map)**

- **Full Release Title:** Shrek - Reekin' Havoc (USA) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AOIE` / `AOI`
- **Release Key:** `AOIE-r0-55158d0a74d6ec54`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AOIE-r0-55158d0a74d6ec54-boot.png) ![Loaded](screenshots/AOIE-r0-55158d0a74d6ec54-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shrek - Reekin' Havoc Save Map](Shrek-Reekin-Havoc-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shrek-reekin-havoc/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`9` ASCII strings · `3` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `36` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `9` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `3` `≥200`) · `1` relative `u32` TOCs · `201` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x86194`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000844`, `0x000874`, `0x000adc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000bf0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a66d0`, `0x0bedf6`, `0x1e3e88`, `0x2c0c10`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
