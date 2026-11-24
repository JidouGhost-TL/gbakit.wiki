# Angel Collection - Mezase! Gakuen no Fashion Leader

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFNJ-r0-6361765826b78e83.html)** · **[Save Format Map](Angel-Collection-Mezase-Gakuen-no-Fashion-Leader-Save-map)**

- **Full Release Title:** Angel Collection - Mezase! Gakuen no Fashion Leader (Japan)
- **Game Code / Family:** `AFNJ` / `AFN`
- **Release Key:** `AFNJ-r0-6361765826b78e83`
- **Engine / SDK Community:** `comm-018`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AFNJ-r0-6361765826b78e83-boot.png) ![Loaded](screenshots/AFNJ-r0-6361765826b78e83-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Angel Collection - Mezase! Gakuen no Fashion Leader Save Map](Angel-Collection-Mezase-Gakuen-no-Fashion-Leader-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/angel-collection-mezase-gakuen-no-fashion-leader/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2741` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`200` Shift-JIS runs · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `7` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `0` `≥200`) · `44` relative `u32` TOCs · `171` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00ac74`, `0x00acf4`, `0x00ad20` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00b080`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x10e012`, `0x10e40c`, `0x1fc9fe`, `0x1fcef6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
