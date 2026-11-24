# Spyro Superpack - Spyro - Season of Ice + Spyro 2 - Season of Flame

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B8SE-r0-79811e584b75260d.html)** · **[Save Format Map](Spyro-Superpack-Spyro-Season-of-Ice-Spyro-2-Season-of-Flame-Save-map)**

- **Full Release Title:** Spyro Superpack - Spyro - Season of Ice + Spyro 2 - Season of Flame (USA)
- **Game Code / Family:** `B8SE` / `B8S`
- **Release Key:** `B8SE-r0-79811e584b75260d`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/B8SE-r0-79811e584b75260d-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Spyro Superpack - Spyro - Season of Ice + Spyro 2 - Season of Flame Save Map](Spyro-Superpack-Spyro-Season-of-Ice-Spyro-2-Season-of-Flame-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spyro-superpack-spyro-season-of-ice-spyro-2-season-of-flame/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1165` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V122`, `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`35` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `7` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `32` ROM pointer tables (`≥32` entries, `2` `≥200`) · `10` relative `u32` TOCs · `298` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11327c`, `0x19bd1e`, `0x233056`, `0x24311c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
