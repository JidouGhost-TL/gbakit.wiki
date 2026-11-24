# Justice League - Injustice for All

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJLE-r0-71c7829c906de735.html)** · **[Save Format Map](Justice-League-Injustice-for-All-Save-map)**

- **Full Release Title:** Justice League - Injustice for All (USA)
- **Game Code / Family:** `AJLE` / `AJL`
- **Release Key:** `AJLE-r0-71c7829c906de735`
- **Engine / SDK Community:** `comm-035`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AJLE-r0-71c7829c906de735-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Justice League - Injustice for All Save Map](Justice-League-Injustice-for-All-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/justice-league-injustice-for-all/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `176` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`929` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `11` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `36` ROM pointer tables (`≥32` entries, `5` `≥200`) · `2` relative `u32` TOCs · `93` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1ce336`, `0x260830`, `0x26093a`, `0x2609e0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
