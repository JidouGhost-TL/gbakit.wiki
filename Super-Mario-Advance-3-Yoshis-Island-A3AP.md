# Super Mario Advance 3 - Yoshi's Island

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3AP-r0-c80b956254d01759.html)** · **[Save Format Map](Super-Mario-Advance-3-Yoshis-Island-A3AP-Save-map)**

- **Full Release Title:** Super Mario Advance 3 - Yoshi's Island (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `A3AP` / `A3A`
- **Release Key:** `A3AP-r0-c80b956254d01759`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Mario Advance 3 - Yoshi's Island Save Map](Super-Mario-Advance-3-Yoshis-Island-A3AP-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/super-mario-advance-3-yoshis-island-a3ap/super-mario-advance-3-yoshis-island-a3ap.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-mario-advance-3-yoshis-island-a3ap/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `19` · **Caller Chains:** `3` · **Python-Verified Checksums:** `4`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0xd8) (`4` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `4` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `52` ROM pointer tables (`≥32` entries, `7` `≥200`) · `6` relative `u32` TOCs · `222` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x11208c`, `0x11228c`, `0x1122a8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x1121c8`, `0x112440`, `0x1126ec`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x13225e`, `0x25c288`, `0x299112`, `0x2a0d3a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
