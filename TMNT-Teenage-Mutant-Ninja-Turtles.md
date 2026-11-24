# TMNT - Teenage Mutant Ninja Turtles

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BEXP-r0-405d0922e27b1448.html)** · **[Save Format Map](TMNT-Teenage-Mutant-Ninja-Turtles-Save-map)**

- **Full Release Title:** TMNT - Teenage Mutant Ninja Turtles (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BEXP` / `BEX`
- **Release Key:** `BEXP-r0-405d0922e27b1448`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BEXP-r0-405d0922e27b1448-boot.png) ![Loaded](screenshots/BEXP-r0-405d0922e27b1448-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[TMNT - Teenage Mutant Ninja Turtles Save Map](TMNT-Teenage-Mutant-Ninja-Turtles-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/tmnt-teenage-mutant-ninja-turtles/tmnt-teenage-mutant-ninja-turtles.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tmnt-teenage-mutant-ninja-turtles/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`668` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `10` · RLE `0x14/15`: `25`
- **Scene & Packaging Footprint:** `25` ROM pointer tables (`≥32` entries, `1` `≥200`) · `32` relative `u32` TOCs · `380` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f013e`, `0x11a90e`, `0x11a932`, `0x14fb34`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
