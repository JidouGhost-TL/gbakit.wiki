# Magical Vacation

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMVJ-r0-a3209cc16050f458.html)** · **[Save Format Map](Magical-Vacation-Save-map)**

- **Full Release Title:** Magical Vacation (Japan)
- **Game Code / Family:** `AMVJ` / `AMV`
- **Release Key:** `AMVJ-r0-a3209cc16050f458`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AMVJ-r0-a3209cc16050f458-boot.png) ![Loaded](screenshots/AMVJ-r0-a3209cc16050f458-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Magical Vacation Save Map](Magical-Vacation-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/magical-vacation/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`6` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `6` `≥200`) · `12` relative `u32` TOCs · `305` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0bf4e0`, `0x0bf53c`, `0x0bf598` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0bf980`, `0x3e1664`, `0x407984`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x40d7b0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x092b9e`, `0x243870`, `0x30dbd6`, `0x3f4388`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
