# Galaxy Angel Game Boy Advance - Moridakusan Tenshi no Full-Course - Okawari Jiyuu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGZJ-r0-f1fb3e2c96d2e780.html)** · **[Save Format Map](Galaxy-Angel-Game-Boy-Advance-Moridakusan-Tenshi-no-Full-Course-Okawari-Jiyuu-Save-map)**

- **Full Release Title:** Galaxy Angel Game Boy Advance - Moridakusan Tenshi no Full-Course - Okawari Jiyuu (Japan)
- **Game Code / Family:** `AGZJ` / `AGZ`
- **Release Key:** `AGZJ-r0-f1fb3e2c96d2e780`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AGZJ-r0-f1fb3e2c96d2e780-boot.png) ![Loaded](screenshots/AGZJ-r0-f1fb3e2c96d2e780-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Galaxy Angel Game Boy Advance - Moridakusan Tenshi no Full-Course - Okawari Jiyuu Save Map](Galaxy-Angel-Game-Boy-Advance-Moridakusan-Tenshi-no-Full-Course-Okawari-Jiyuu-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/galaxy-angel-game-boy-advance-moridakusan-tenshi-no-full-course-okawari-jiyuu/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `3055` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`26` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `3` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `14` ROM pointer tables (`≥32` entries, `1` `≥200`) · `4` relative `u32` TOCs · `255` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x139888`, `0x16b21e`, `0x1a7f12`, `0x25784c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
