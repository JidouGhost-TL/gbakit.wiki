# Shrek - Swamp Kart Speedway

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AS4E-r0-29807b45c7faf85b.html)** · **[Save Format Map](Shrek-Swamp-Kart-Speedway-Save-map)**

- **Full Release Title:** Shrek - Swamp Kart Speedway (USA, Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AS4E` / `AS4`
- **Release Key:** `AS4E-r0-29807b45c7faf85b`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AS4E-r0-29807b45c7faf85b-boot.png) ![Loaded](screenshots/AS4E-r0-29807b45c7faf85b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shrek - Swamp Kart Speedway Save Map](Shrek-Swamp-Kart-Speedway-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shrek-swamp-kart-speedway/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1494` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`126` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `45` · Huffman `0x13`: `11` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `16` `≥200`) · `9` relative `u32` TOCs · `333` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x49f1d6` · `0x49f214`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000410`, `0x000474`, `0x00049c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0007b0`, `0x00500c`, `0x005164`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x005634`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x64f3bc`, `0x654818`, `0x659998`, `0x663f68`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
