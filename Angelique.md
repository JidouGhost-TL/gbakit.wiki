# Angelique

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AAGJ-r0-2848bd6bb017d2a8.html)** · **[Save Format Map](Angelique-Save-map)**

- **Full Release Title:** Angelique (Japan)
- **Game Code / Family:** `AAGJ` / `AAG`
- **Release Key:** `AAGJ-r0-2848bd6bb017d2a8`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AAGJ-r0-2848bd6bb017d2a8-boot.png) ![Loaded](screenshots/AAGJ-r0-2848bd6bb017d2a8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Angelique Save Map](Angelique-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/angelique/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1072` · RLE (`0x30`): `0` · Compressed Pointer Tables: `9` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `19` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `13` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `121` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x39c794`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0941bc`, `0x094f98`, `0x09aeda`, `0x28b802`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
