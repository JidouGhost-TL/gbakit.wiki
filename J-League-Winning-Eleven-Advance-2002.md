# J.League Winning Eleven Advance 2002

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2JJ-r0-49115d02cb64ae7c.html)** · **[Save Format Map](J-League-Winning-Eleven-Advance-2002-Save-map)**

- **Full Release Title:** J.League Winning Eleven Advance 2002 (Japan)
- **Game Code / Family:** `A2JJ` / `A2J`
- **Release Key:** `A2JJ-r0-49115d02cb64ae7c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A2JJ-r0-49115d02cb64ae7c-boot.png) ![Loaded](screenshots/A2JJ-r0-49115d02cb64ae7c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[J.League Winning Eleven Advance 2002 Save Map](J-League-Winning-Eleven-Advance-2002-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/j-league-winning-eleven-advance-2002/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`5` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `28` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `3` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `203` ROM pointer tables (`≥32` entries, `8` `≥200`) · `0` relative `u32` TOCs · `91` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x009c20`, `0x009f08`, `0x00a208` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0ca29c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x230f06`, `0x231a58`, `0x276a4e`, `0x28344a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
