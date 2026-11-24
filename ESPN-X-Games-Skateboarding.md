# ESPN X-Games Skateboarding

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AXSP-r0-48a6a7bf74872ba1.html)** · **[Save Format Map](ESPN-X-Games-Skateboarding-Save-map)**

- **Full Release Title:** ESPN X-Games Skateboarding (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AXSP` / `AXS`
- **Release Key:** `AXSP-r0-48a6a7bf74872ba1`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AXSP-r0-48a6a7bf74872ba1-boot.png) ![Loaded](screenshots/AXSP-r0-48a6a7bf74872ba1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[ESPN X-Games Skateboarding Save Map](ESPN-X-Games-Skateboarding-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/espn-x-games-skateboarding/espn-x-games-skateboarding.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/espn-x-games-skateboarding/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `15` · **Caller Chains:** `3` · **Python-Verified Checksums:** `2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`28` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `9` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `75` ROM pointer tables (`≥32` entries, `3` `≥200`) · `12` relative `u32` TOCs · `463` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cd982`, `0x0fd29e`, `0x0fef66`, `0x10393c` · ARM SWI 0x25 (`0xEF000025`): `0x4b4130`, `0x639530`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
