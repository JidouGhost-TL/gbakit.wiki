# Game & Watch Gallery 4

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AQWE-r0-8166a4d8a307999d.html)** · **[Save Format Map](Game-and-Watch-Gallery-4-Save-map)**

- **Full Release Title:** Game & Watch Gallery 4 (USA)
- **Game Code / Family:** `AQWE` / `AQW`
- **Release Key:** `AQWE-r0-8166a4d8a307999d`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AQWE-r0-8166a4d8a307999d-boot.png) ![Loaded](screenshots/AQWE-r0-8166a4d8a307999d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Game & Watch Gallery 4 Save Map](Game-and-Watch-Gallery-4-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/game-and-watch-gallery-4/game-and-watch-gallery-4.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/game-and-watch-gallery-4/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `20` · **Caller Chains:** `5` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII · custom 1-byte charmap (base 'A' = 0xa1) (`8` ASCII strings · `1` Shift-JIS runs · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `19` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `56` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `300` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01517c`, `0x0151d8`, `0x0155a4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x015298`, `0x0152fc`, `0x015368`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x050658`, `0x0c3e16`, `0x129aee`, `0x1300ae`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
