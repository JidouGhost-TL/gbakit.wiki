# Sword of Mana

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AVSE-r0-767d6139a8d5a9c7.html)** · **[Save Format Map](Sword-of-Mana-Save-map)**

- **Full Release Title:** Sword of Mana (USA, Australia)
- **Game Code / Family:** `AVSE` / `AVS`
- **Release Key:** `AVSE-r0-767d6139a8d5a9c7`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AVSE-r0-767d6139a8d5a9c7-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sword of Mana Save Map](Sword-of-Mana-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sword-of-mana/sword-of-mana.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sword-of-mana/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2111` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH512_V131`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`59` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `5` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `48` ROM pointer tables (`≥32` entries, `6` `≥200`) · `36` relative `u32` TOCs · `455` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00160c`, `0x017a74`, `0x017aa8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x08f480`, `0x4002b0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x3dca18`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2ccda0`, `0x2ce1e8`, `0x2ce314`, `0x2cfd6e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
