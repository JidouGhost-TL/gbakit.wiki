# Love Hina Advance - Shukufuku no Kane wa Naru Kana

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALHJ-r0-462ea93e2fc8a6b1.html)** · **[Save Format Map](Love-Hina-Advance-Shukufuku-no-Kane-wa-Naru-Kana-Save-map)**

- **Full Release Title:** Love Hina Advance - Shukufuku no Kane wa Naru Kana (Japan)
- **Game Code / Family:** `ALHJ` / `ALH`
- **Release Key:** `ALHJ-r0-462ea93e2fc8a6b1`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ALHJ-r0-462ea93e2fc8a6b1-boot.png) ![Loaded](screenshots/ALHJ-r0-462ea93e2fc8a6b1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Love Hina Advance - Shukufuku no Kane wa Naru Kana Save Map](Love-Hina-Advance-Shukufuku-no-Kane-wa-Naru-Kana-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/love-hina-advance-shukufuku-no-kane-wa-naru-kana/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1550` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V121`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`2` ASCII strings · `41` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `66` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0602e4`, `0x06428a`, `0x065f68`, `0x06770a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
