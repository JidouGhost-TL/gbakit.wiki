# Over the Hedge - Hammy Goes Nuts!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BH7E-r0-097774a246b85fde.html)** · **[Save Format Map](Over-the-Hedge-Hammy-Goes-Nuts-Save-map)**

- **Full Release Title:** Over the Hedge - Hammy Goes Nuts! (USA)
- **Game Code / Family:** `BH7E` / `BH7`
- **Release Key:** `BH7E-r0-097774a246b85fde`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BH7E-r0-097774a246b85fde-boot.png) ![Loaded](screenshots/BH7E-r0-097774a246b85fde-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Over the Hedge - Hammy Goes Nuts! Save Map](Over-the-Hedge-Hammy-Goes-Nuts-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/over-the-hedge-hammy-goes-nuts/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `16` · RLE (`0x30`): `4` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`687` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `4` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `2` `≥200`) · `62` relative `u32` TOCs · `298` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x006fe8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
