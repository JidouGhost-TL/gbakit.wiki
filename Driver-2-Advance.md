# Driver 2 Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADUE-r0-016a292a2d2faf4d.html)** · **[Save Format Map](Driver-2-Advance-Save-map)**

- **Full Release Title:** Driver 2 Advance (USA)
- **Game Code / Family:** `ADUE` / `ADU`
- **Release Key:** `ADUE-r0-016a292a2d2faf4d`
- **Engine / SDK Community:** `comm-036`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ADUE-r0-016a292a2d2faf4d-boot.png) ![Loaded](screenshots/ADUE-r0-016a292a2d2faf4d-loaded.png) ![Live VRAM Tiles](screenshots/ADUE-r0-016a292a2d2faf4d-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Driver 2 Advance Save Map](Driver-2-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/driver-2-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `41` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `280` non-zero tiles · `2` active palettes · VRAM ROM matches: `35/35` · PRAM ROM matches: `0/0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,239` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `27` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `15` · RLE `0x14/15`: `29`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `3` `≥200`) · `32` relative `u32` TOCs · `185` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b952a`, `0x106b0c`, `0x148076`, `0x17056a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
