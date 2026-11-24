# Relaxuma na Mainichi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BR9J-r0-cf5237d713c60b9f.html)** · **[Save Format Map](Relaxuma-na-Mainichi-Save-map)**

- **Full Release Title:** Relaxuma na Mainichi (Japan)
- **Game Code / Family:** `BR9J` / `BR9`
- **Release Key:** `BR9J-r0-cf5237d713c60b9f`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BR9J-r0-cf5237d713c60b9f-boot.png) ![Loaded](screenshots/BR9J-r0-cf5237d713c60b9f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Relaxuma na Mainichi Save Map](Relaxuma-na-Mainichi-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/relaxuma-na-mainichi/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `805` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`2` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `38` · LZ77 `0x11/12`: `30` · Huffman `0x13`: `3` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `4` `≥200`) · `2` relative `u32` TOCs · `178` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0024d0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0984ce`, `0x0adebe`, `0x0d8f80`, `0x0dad36`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
