# Robot Wars - Extreme Destruction

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ARSP-r0-a019c481d0158319.html)** · **[Save Format Map](Robot-Wars-Extreme-Destruction-Save-map)**

- **Full Release Title:** Robot Wars - Extreme Destruction (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `ARSP` / `ARS`
- **Release Key:** `ARSP-r0-a019c481d0158319`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ARSP-r0-a019c481d0158319-boot.png) ![Loaded](screenshots/ARSP-r0-a019c481d0158319-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Robot Wars - Extreme Destruction Save Map](Robot-Wars-Extreme-Destruction-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/robot-wars-extreme-destruction/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `1` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `2` `≥200`) · `81` relative `u32` TOCs · `296` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x025678`, `0x0306f4`, `0x030738` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x030948`, `0x030998`, `0x030d00`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c5264`, `0x215b92`, `0x2724ca`, `0x2806d0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
