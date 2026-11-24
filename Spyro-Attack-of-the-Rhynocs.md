# Spyro - Attack of the Rhynocs

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AOWE-r0-65a929eae6786ac3.html)** · **[Save Format Map](Spyro-Attack-of-the-Rhynocs-Save-map)**

- **Full Release Title:** Spyro - Attack of the Rhynocs (USA)
- **Game Code / Family:** `AOWE` / `AOW`
- **Release Key:** `AOWE-r0-65a929eae6786ac3`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AOWE-r0-65a929eae6786ac3-boot.png) ![Loaded](screenshots/AOWE-r0-65a929eae6786ac3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Spyro - Attack of the Rhynocs Save Map](Spyro-Attack-of-the-Rhynocs-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spyro-attack-of-the-rhynocs/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1203` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`17` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `24` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `10` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `1` `≥200`) · `1` relative `u32` TOCs · `164` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x012990`, `0x012ba4`, `0x012c4c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x013438`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06e008`, `0x09d270`, `0x0e18d6`, `0x1f7520`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
