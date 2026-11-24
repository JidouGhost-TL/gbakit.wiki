# Kill Switch

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKHP-r0-75fadb803e577dc3.html)** · **[Save Format Map](Kill-Switch-Save-map)**

- **Full Release Title:** Kill Switch (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BKHP` / `BKH`
- **Release Key:** `BKHP-r0-75fadb803e577dc3`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BKHP-r0-75fadb803e577dc3-boot.png) ![Loaded](screenshots/BKHP-r0-75fadb803e577dc3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kill Switch Save Map](Kill-Switch-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kill-switch/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`152` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `5` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `1` `≥200`) · `14` relative `u32` TOCs · `245` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12fda0`, `0x132b7c`, `0x13b158`, `0x1b2b1c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
