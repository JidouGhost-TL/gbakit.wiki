# Lord of the Rings, The - The Fellowship of the Ring

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALOE-r0-ef7529eacc8f68eb.html)** · **[Save Format Map](Lord-of-the-Rings-The-The-Fellowship-of-the-Ring-Save-map)**

- **Full Release Title:** Lord of the Rings, The - The Fellowship of the Ring (USA)
- **Game Code / Family:** `ALOE` / `ALO`
- **Release Key:** `ALOE-r0-ef7529eacc8f68eb`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Lord of the Rings, The - The Fellowship of the Ring Save Map](Lord-of-the-Rings-The-The-Fellowship-of-the-Ring-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lord-of-the-rings-the-the-fellowship-of-the-ring/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `41` · RLE (`0x30`): `1` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`4,434` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `37` · LZ77 `0x11/12`: `349` · Huffman `0x13`: `10` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `3` `≥200`) · `53` relative `u32` TOCs · `122` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0aea60`, `0x13ff82`, `0x20008c`, `0x443b92`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
