# Di Gi Charat - DigiCommunication

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3OJ-r0-a5e2549851554af9.html)** · **[Save Format Map](Di-Gi-Charat-DigiCommunication-Save-map)**

- **Full Release Title:** Di Gi Charat - DigiCommunication (Japan)
- **Game Code / Family:** `A3OJ` / `A3O`
- **Release Key:** `A3OJ-r0-a5e2549851554af9`
- **Engine / SDK Community:** `comm-050`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A3OJ-r0-a5e2549851554af9-boot.png) ![Loaded](screenshots/A3OJ-r0-a5e2549851554af9-loaded.png) ![Live VRAM Tiles](screenshots/A3OJ-r0-a5e2549851554af9-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Di Gi Charat - DigiCommunication Save Map](Di-Gi-Charat-DigiCommunication-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/di-gi-charat-digicommunication/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`
- **Live mGBA VRAM/PRAM Probe (600f):** `1691` non-zero tiles · `18` active palettes · VRAM ROM matches: `0/203` · PRAM ROM matches: `0/3`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`708` ASCII strings · `94` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `17` ROM pointer tables (`≥32` entries, `2` `≥200`) · `54` relative `u32` TOCs · `172` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0b2670`, `0x0b2914`, `0x0b2cdc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0b2c7c`, `0x0b2cd4`, `0x0b2d44`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2ff654`, `0x3b9d6e`, `0x414e7c`, `0x4a32c6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
