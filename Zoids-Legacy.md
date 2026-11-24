# Zoids - Legacy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZ2E-r0-0379d0e57d77783e.html)** · **[Save Format Map](Zoids-Legacy-Save-map)**

- **Full Release Title:** Zoids - Legacy (USA)
- **Game Code / Family:** `AZ2E` / `AZ2`
- **Release Key:** `AZ2E-r0-0379d0e57d77783e`
- **Engine / SDK Community:** `comm-056`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AZ2E-r0-0379d0e57d77783e-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Zoids - Legacy Save Map](Zoids-Legacy-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/zoids-legacy/zoids-legacy.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/zoids-legacy/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `3256` · RLE (`0x30`): `0` · Compressed Pointer Tables: `12` · SDK Save Tags: `SRAM_F_V103`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`12` ASCII strings · `24` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `23` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `17` · RLE `0x14/15`: `24`
- **Scene & Packaging Footprint:** `46` ROM pointer tables (`≥32` entries, `10` `≥200`) · `0` relative `u32` TOCs · `230` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0930a8`, `0x093128`, `0x093154` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0934c0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x255798`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x110770`, `0x11e556`, `0x137088`, `0x14beac`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
