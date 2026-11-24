# Famicom Mini 28 - Famicom Tantei Club Part II - Ushiro ni Tatsu Shoujo - Zen, Kouhen

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FTUJ-r0-ce14d1339e75d82d.html)** · **[Save Format Map](Famicom-Mini-28-Famicom-Tantei-Club-Part-II-Ushiro-ni-Tatsu-Shoujo-Zen-Kouhen-Save-map)**

- **Full Release Title:** Famicom Mini 28 - Famicom Tantei Club Part II - Ushiro ni Tatsu Shoujo - Zen, Kouhen (Japan)
- **Game Code / Family:** `FTUJ` / `FTU`
- **Release Key:** `FTUJ-r0-ce14d1339e75d82d`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FTUJ-r0-ce14d1339e75d82d-boot.png) ![Loaded](screenshots/FTUJ-r0-ce14d1339e75d82d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 28 - Famicom Tantei Club Part II - Ushiro ni Tatsu Shoujo - Zen, Kouhen Save Map](Famicom-Mini-28-Famicom-Tantei-Club-Part-II-Ushiro-ni-Tatsu-Shoujo-Zen-Kouhen-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-28-famicom-tantei-club-part-ii-ushiro-ni-tatsu-shoujo-zen-kouhen/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `22` · LZ77 `0x11/12`: `23` · Huffman `0x13`: `13` · RLE `0x14/15`: `31`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `97` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x036b5e`, `0x051258`, `0x05a506`, `0x068830`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
