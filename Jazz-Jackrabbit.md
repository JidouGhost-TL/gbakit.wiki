# Jazz Jackrabbit

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJJE-r0-0269dcc38d02e354.html)** · **[Save Format Map](Jazz-Jackrabbit-Save-map)**

- **Full Release Title:** Jazz Jackrabbit (USA, Europe)
- **Game Code / Family:** `AJJE` / `AJJ`
- **Release Key:** `AJJE-r0-0269dcc38d02e354`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AJJE-r0-0269dcc38d02e354-boot.png) ![Loaded](screenshots/AJJE-r0-0269dcc38d02e354-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Jazz Jackrabbit Save Map](Jazz-Jackrabbit-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/jazz-jackrabbit/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `12` · RLE (`0x30`): `1` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V120`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`678` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `21` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `7` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `17` ROM pointer tables (`≥32` entries, `0` `≥200`) · `40` relative `u32` TOCs · `447` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0023e0`, `0x00243c`, `0x002800` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0024f8`, `0x002560`, `0x0025d0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x08d1b6`, `0x31a542`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
