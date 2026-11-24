# Pyuu to Fuku! Jaguar - Byoo to Deru! Megane-kun

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPBJ-r0-f4bf6c111e9b4a6c.html)** · **[Save Format Map](Pyuu-to-Fuku-Jaguar-Byoo-to-Deru-Megane-kun-Save-map)**

- **Full Release Title:** Pyuu to Fuku! Jaguar - Byoo to Deru! Megane-kun (Japan)
- **Game Code / Family:** `BPBJ` / `BPB`
- **Release Key:** `BPBJ-r0-f4bf6c111e9b4a6c`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BPBJ-r0-f4bf6c111e9b4a6c-boot.png) ![Loaded](screenshots/BPBJ-r0-f4bf6c111e9b4a6c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pyuu to Fuku! Jaguar - Byoo to Deru! Megane-kun Save Map](Pyuu-to-Fuku-Jaguar-Byoo-to-Deru-Megane-kun-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pyuu-to-fuku-jaguar-byoo-to-deru-megane-kun/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1797` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `SRAM_V113`, `SRAM_F_V103`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`9` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `29` · LZ77 `0x11/12`: `41` · Huffman `0x13`: `14` · RLE `0x14/15`: `42`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `0` `≥200`) · `7` relative `u32` TOCs · `311` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07b032`, `0x0881ae`, `0x0be256`, `0x10f4e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
