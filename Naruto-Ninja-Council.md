# Naruto - Ninja Council

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A7AE-r0-0108679db5f628eb.html)** · **[Save Format Map](Naruto-Ninja-Council-Save-map)**

- **Full Release Title:** Naruto - Ninja Council (USA)
- **Game Code / Family:** `A7AE` / `A7A`
- **Release Key:** `A7AE-r0-0108679db5f628eb`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A7AE-r0-0108679db5f628eb-boot.png) ![Loaded](screenshots/A7AE-r0-0108679db5f628eb-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Naruto - Ninja Council Save Map](Naruto-Ninja-Council-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/naruto-ninja-council/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`20` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `4` · RLE `0x14/15`: `25`
- **Scene & Packaging Footprint:** `68` ROM pointer tables (`≥32` entries, `3` `≥200`) · `44` relative `u32` TOCs · `323` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x275516`, `0x2e8d22`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
