# Prince of Persia - The Sands of Time

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPYE-r0-bd6f9244bfad17b5.html)** · **[Save Format Map](Prince-of-Persia-The-Sands-of-Time-Save-map)**

- **Full Release Title:** Prince of Persia - The Sands of Time (USA) (En,Fr,Es)
- **Game Code / Family:** `BPYE` / `BPY`
- **Release Key:** `BPYE-r0-bd6f9244bfad17b5`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Prince of Persia - The Sands of Time Save Map](Prince-of-Persia-The-Sands-of-Time-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/prince-of-persia-the-sands-of-time/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `82` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`773` ASCII strings · `21` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `12` · RLE `0x14/15`: `24`
- **Scene & Packaging Footprint:** `66` ROM pointer tables (`≥32` entries, `1` `≥200`) · `38` relative `u32` TOCs · `184` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x090038`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0900bc`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0900b4`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x090110`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x090034`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0900b8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x090030`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0900c0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c07d4`, `0x0fd530`, `0x0fff82`, `0x186306`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
