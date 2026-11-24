# Castlevania - Circle of the Moon

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AAME-r0-ad9fabaf4398e0f4.html)** · **[Save Format Map](Castlevania-Circle-of-the-Moon-Save-map)**

- **Full Release Title:** Castlevania - Circle of the Moon (USA)
- **Game Code / Family:** `AAME` / `AAM`
- **Release Key:** `AAME-r0-ad9fabaf4398e0f4`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Castlevania - Circle of the Moon Save Map](Castlevania-Circle-of-the-Moon-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/castlevania-circle-of-the-moon/castlevania-circle-of-the-moon.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/castlevania-circle-of-the-moon/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `5` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`4` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `9` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `9` `≥200`) · `51` relative `u32` TOCs · `293` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12637c`, `0x13038a`, `0x17232a`, `0x18434c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
