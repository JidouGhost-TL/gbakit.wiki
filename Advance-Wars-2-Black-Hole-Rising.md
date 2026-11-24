# Advance Wars 2 - Black Hole Rising

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AW2E-r0-ef3cc89273f9df88.html)** · **[Save Format Map](Advance-Wars-2-Black-Hole-Rising-Save-map)**

- **Full Release Title:** Advance Wars 2 - Black Hole Rising (USA)
- **Game Code / Family:** `AW2E` / `AW2`
- **Release Key:** `AW2E-r0-ef3cc89273f9df88`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Advance Wars 2 - Black Hole Rising Save Map](Advance-Wars-2-Black-Hole-Rising-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/advance-wars-2-black-hole-rising/advance-wars-2-black-hole-rising.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/advance-wars-2-black-hole-rising/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `19` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`5,777` ASCII strings · `28` Shift-JIS runs · `4` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `32` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `9` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `40` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `136` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x02eae4`, `0x02eb98`, `0x02ebf4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02ee4c`, `0x063104`, `0x063168`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x08aac6`, `0x0a8efc`, `0x1b2efa`, `0x3052a6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
