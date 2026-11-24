# Klonoa 2 - Dream Champ Tournament

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AN6E-r0-2309b8c97aeb7fb6.html)** · **[Save Format Map](Klonoa-2-Dream-Champ-Tournament-Save-map)**

- **Full Release Title:** Klonoa 2 - Dream Champ Tournament (USA)
- **Game Code / Family:** `AN6E` / `AN6`
- **Release Key:** `AN6E-r0-2309b8c97aeb7fb6`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AN6E-r0-2309b8c97aeb7fb6-boot.png) ![Loaded](screenshots/AN6E-r0-2309b8c97aeb7fb6-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Klonoa 2 - Dream Champ Tournament Save Map](Klonoa-2-Dream-Champ-Tournament-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/klonoa-2-dream-champ-tournament/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `42` · RLE (`0x30`): `215` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `14` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `48` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `113` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c498c`, `0x222ae8`, `0x223e8c`, `0x23c848`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
