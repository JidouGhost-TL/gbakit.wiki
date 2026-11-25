# Zen-Nihon GT Senshuken

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGTJ-r0-d9c8819be3b4ef9a.html)** · **[Save Format Map](Zen-Nihon-GT-Senshuken-Save-map)**

- **Full Release Title:** Zen-Nihon GT Senshuken (Japan)
- **Game Code / Family:** `AGTJ` / `AGT`
- **Release Key:** `AGTJ-r0-d9c8819be3b4ef9a`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AGTJ-r0-d9c8819be3b4ef9a-boot.png) ![Loaded](screenshots/AGTJ-r0-d9c8819be3b4ef9a-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Zen-Nihon GT Senshuken Save Map](Zen-Nihon-GT-Senshuken-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/zen-nihon-gt-senshuken/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `323` · RLE (`0x30`): `76` · Compressed Pointer Tables: `31` · SDK Save Tags: `FLASH_V121`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`3` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `3` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `86` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x04d068`, `0x04d1f8`, `0x04d388` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x04fa30`, `0x0518c8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a8010`, `0x0afdb0`, `0x0dd978`, `0x140452`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
