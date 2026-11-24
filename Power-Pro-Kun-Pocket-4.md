# Power Pro Kun Pocket 4

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AP4J-r0-97f00aac3b27e150.html)** · **[Save Format Map](Power-Pro-Kun-Pocket-4-Save-map)**

- **Full Release Title:** Power Pro Kun Pocket 4 (Japan)
- **Game Code / Family:** `AP4J` / `AP4`
- **Release Key:** `AP4J-r0-97f00aac3b27e150`
- **Engine / SDK Community:** `comm-030`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AP4J-r0-97f00aac3b27e150-boot.png) ![Loaded](screenshots/AP4J-r0-97f00aac3b27e150-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Power Pro Kun Pocket 4 Save Map](Power-Pro-Kun-Pocket-4-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/power-pro-kun-pocket-4/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`39` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `160` ROM pointer tables (`≥32` entries, `14` `≥200`) · `3` relative `u32` TOCs · `474` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004e08`, `0x004e2c`, `0x004e8c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005304`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x75c2bc`, `0x7865b6`, `0x7868dc`, `0x7f1d8c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
