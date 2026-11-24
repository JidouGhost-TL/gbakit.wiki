# Nakayoshi Pet Advance Series 1 - Kawaii Hamster

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AH7J-r0-fc54e999abd3a0bb.html)** · **[Save Format Map](Nakayoshi-Pet-Advance-Series-1-Kawaii-Hamster-Save-map)**

- **Full Release Title:** Nakayoshi Pet Advance Series 1 - Kawaii Hamster (Japan)
- **Game Code / Family:** `AH7J` / `AH7`
- **Release Key:** `AH7J-r0-fc54e999abd3a0bb`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AH7J-r0-fc54e999abd3a0bb-boot.png) ![Loaded](screenshots/AH7J-r0-fc54e999abd3a0bb-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Nakayoshi Pet Advance Series 1 - Kawaii Hamster Save Map](Nakayoshi-Pet-Advance-Series-1-Kawaii-Hamster-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/nakayoshi-pet-advance-series-1-kawaii-hamster/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `34` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`, `SRAM_V112`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `2` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `31` ROM pointer tables (`≥32` entries, `3` `≥200`) · `1` relative `u32` TOCs · `329` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0022b4`, `0x002318`, `0x002340` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002654`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x097d32`, `0x09b420`, `0x0a486e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
