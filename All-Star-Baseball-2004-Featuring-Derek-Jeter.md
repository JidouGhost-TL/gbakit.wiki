# All-Star Baseball 2004 Featuring Derek Jeter

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AA7E-r0-06c9b7dd1dc90920.html)** · **[Save Format Map](All-Star-Baseball-2004-Featuring-Derek-Jeter-Save-map)**

- **Full Release Title:** All-Star Baseball 2004 Featuring Derek Jeter (USA)
- **Game Code / Family:** `AA7E` / `AA7`
- **Release Key:** `AA7E-r0-06c9b7dd1dc90920`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AA7E-r0-06c9b7dd1dc90920-boot.png) ![Loaded](screenshots/AA7E-r0-06c9b7dd1dc90920-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[All-Star Baseball 2004 Featuring Derek Jeter Save Map](All-Star-Baseball-2004-Featuring-Derek-Jeter-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/all-star-baseball-2004-featuring-derek-jeter/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `127` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`1,558` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `7` · RLE `0x14/15`: `74`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `4` `≥200`) · `29` relative `u32` TOCs · `192` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x042ca4`, `0x042cf4`, `0x042d84` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x042eac`, `0x043000`, `0x0445bc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x04b734`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x04b7b4`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x04b738`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x04b7ac`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x04b7b0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x04b9a8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x04b6d0`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x04b7a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x09692c`, `0x279a66`, `0x3962c2`, `0x3a72ce`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
