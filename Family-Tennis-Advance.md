# Family Tennis Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AATJ-r0-7bfcc48058d6602c.html)** · **[Save Format Map](Family-Tennis-Advance-Save-map)**

- **Full Release Title:** Family Tennis Advance (Japan)
- **Game Code / Family:** `AATJ` / `AAT`
- **Release Key:** `AATJ-r0-7bfcc48058d6602c`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AATJ-r0-7bfcc48058d6602c-boot.png) ![Loaded](screenshots/AATJ-r0-7bfcc48058d6602c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Family Tennis Advance Save Map](Family-Tennis-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/family-tennis-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `3` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `7` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `88` ROM pointer tables (`≥32` entries, `8` `≥200`) · `0` relative `u32` TOCs · `158` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002618`, `0x002680`, `0x0026ac` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002a20`, `0x002c00`, `0x002c64`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x01dcb2`, `0x1530c2`, `0x1b531e`, `0x2728be`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
