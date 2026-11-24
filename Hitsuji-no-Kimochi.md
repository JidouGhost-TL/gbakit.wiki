# Hitsuji no Kimochi.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHIJ-r0-513e6e6f8fda8739.html)** · **[Save Format Map](Hitsuji-no-Kimochi-Save-map)**

- **Full Release Title:** Hitsuji no Kimochi. (Japan)
- **Game Code / Family:** `AHIJ` / `AHI`
- **Release Key:** `AHIJ-r0-513e6e6f8fda8739`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AHIJ-r0-513e6e6f8fda8739-boot.png) ![Loaded](screenshots/AHIJ-r0-513e6e6f8fda8739-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hitsuji no Kimochi. Save Map](Hitsuji-no-Kimochi-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hitsuji-no-kimochi/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `15` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`585` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `38` · Huffman `0x13`: `3` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `6` `≥200`) · `10` relative `u32` TOCs · `118` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0eb4c4`, `0x1316a8`, `0x135210`, `0x17968c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
