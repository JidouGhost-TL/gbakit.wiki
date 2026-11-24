# Monster Rancher Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMFE-r0-127e6b1c9f28eecf.html)** · **[Save Format Map](Monster-Rancher-Advance-Save-map)**

- **Full Release Title:** Monster Rancher Advance (USA)
- **Game Code / Family:** `AMFE` / `AMF`
- **Release Key:** `AMFE-r0-127e6b1c9f28eecf`
- **Engine / SDK Community:** `comm-058`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AMFE-r0-127e6b1c9f28eecf-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Monster Rancher Advance Save Map](Monster-Rancher-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/monster-rancher-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `52` · RLE (`0x30`): `1504` · Compressed Pointer Tables: `7` · SDK Save Tags: `SRAM_F_V102`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`6` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `8` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `4` `≥200`) · `25` relative `u32` TOCs · `179` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x047818`, `0x047858`, `0x047a6c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x047b58`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x03b4d0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x164bd0`, `0x368530`, `0x38300a`, `0x3ad5dc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
