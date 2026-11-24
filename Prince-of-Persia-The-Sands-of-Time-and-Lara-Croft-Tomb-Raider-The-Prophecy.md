# Prince of Persia - The Sands of Time & Lara Croft Tomb Raider - The Prophecy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2QP-r0-71c873f542a90c48.html)** · **[Save Format Map](Prince-of-Persia-The-Sands-of-Time-and-Lara-Croft-Tomb-Raider-The-Prophecy-Save-map)**

- **Full Release Title:** Prince of Persia - The Sands of Time & Lara Croft Tomb Raider - The Prophecy (Europe) (En,Fr,De,Es,It,Nl+En,Fr,De,Es,It)
- **Game Code / Family:** `B2QP` / `B2Q`
- **Release Key:** `B2QP-r0-71c873f542a90c48`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B2QP-r0-71c873f542a90c48-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Prince of Persia - The Sands of Time & Lara Croft Tomb Raider - The Prophecy Save Map](Prince-of-Persia-The-Sands-of-Time-and-Lara-Croft-Tomb-Raider-The-Prophecy-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/prince-of-persia-the-sands-of-time-and-lara-croft-tomb-raider-the-prophecy/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `210` · RLE (`0x30`): `24` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,956` ASCII strings · `24` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `8` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `80` ROM pointer tables (`≥32` entries, `3` `≥200`) · `91` relative `u32` TOCs · `242` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x890394`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x890420`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x890418`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x890474`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x890390`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x89041c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x89038c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x890424`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0eb0d2`, `0x1889c2`, `0x207d0c`, `0x2d3764`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
