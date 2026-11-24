# Ultimate Card Games

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUCE-r1-1cb43fee141440f0.html)** · **[Save Format Map](Ultimate-Card-Games-Save-map)**

- **Full Release Title:** Ultimate Card Games (USA) (Rev 1)
- **Game Code / Family:** `BUCE` / `BUC`
- **Release Key:** `BUCE-r1-1cb43fee141440f0`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BUCE-r1-1cb43fee141440f0-boot.png) ![Loaded](screenshots/BUCE-r1-1cb43fee141440f0-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ultimate Card Games Save Map](Ultimate-Card-Games-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ultimate-card-games/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,021` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `1` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `38` ROM pointer tables (`≥32` entries, `3` `≥200`) · `3` relative `u32` TOCs · `256` OAM metasprite hits · FourCC archives: `MThd`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x096a14`, `0x096ab4`, `0x096bb4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x09785c`, `0x097f00`, `0x098910`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a5632`, `0x289d5e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
