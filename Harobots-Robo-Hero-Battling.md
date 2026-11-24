# Harobots - Robo Hero Battling!!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHQJ-r0-d7bfd8496114bb6e.html)** · **[Save Format Map](Harobots-Robo-Hero-Battling-Save-map)**

- **Full Release Title:** Harobots - Robo Hero Battling!! (Japan)
- **Game Code / Family:** `AHQJ` / `AHQ`
- **Release Key:** `AHQJ-r0-d7bfd8496114bb6e`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AHQJ-r0-d7bfd8496114bb6e-boot.png) ![Loaded](screenshots/AHQJ-r0-d7bfd8496114bb6e-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Harobots - Robo Hero Battling!! Save Map](Harobots-Robo-Hero-Battling-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/harobots-robo-hero-battling/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1537` · RLE (`0x30`): `0` · Compressed Pointer Tables: `17` · SDK Save Tags: `SRAM_V112`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `6` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `52` ROM pointer tables (`≥32` entries, `10` `≥200`) · `6` relative `u32` TOCs · `229` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001840`, `0x0018c0`, `0x0018ec` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001c4c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x132fc4`, `0x1782f8`, `0x29a008`, `0x2a2dbc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
