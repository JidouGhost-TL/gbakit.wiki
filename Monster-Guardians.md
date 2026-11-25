# Monster Guardians

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMNJ-r0-5e9225a73f1f753f.html)** · **[Save Format Map](Monster-Guardians-Save-map)**

- **Full Release Title:** Monster Guardians (Japan)
- **Game Code / Family:** `AMNJ` / `AMN`
- **Release Key:** `AMNJ-r0-5e9225a73f1f753f`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AMNJ-r0-5e9225a73f1f753f-boot.png) ![Loaded](screenshots/AMNJ-r0-5e9225a73f1f753f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Monster Guardians Save Map](Monster-Guardians-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/monster-guardians/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V110`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `42` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `4` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `1` `≥200`) · `10` relative `u32` TOCs · `176` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00fff0`, `0x010190`, `0x0101fc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0101f4`, `0x089584`, `0x08b41c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ea28c`, `0x1248ce`, `0x13848c`, `0x1497ca`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
