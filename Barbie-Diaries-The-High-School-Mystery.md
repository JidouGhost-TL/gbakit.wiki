# Barbie Diaries, The - High School Mystery

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BBIE-r0-52c2a27f914de65d.html)** · **[Save Format Map](Barbie-Diaries-The-High-School-Mystery-Save-map)**

- **Full Release Title:** Barbie Diaries, The - High School Mystery (USA)
- **Game Code / Family:** `BBIE` / `BBI`
- **Release Key:** `BBIE-r0-52c2a27f914de65d`
- **Engine / SDK Community:** `comm-031`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Barbie Diaries, The - High School Mystery Save Map](Barbie-Diaries-The-High-School-Mystery-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/barbie-diaries-the-high-school-mystery/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `353` · RLE (`0x30`): `1410` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`862` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `4` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `14` ROM pointer tables (`≥32` entries, `1` `≥200`) · `2` relative `u32` TOCs · `188` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x099a3c`, `0x477cbe`, `0x4b4084`, `0x4c92b4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
