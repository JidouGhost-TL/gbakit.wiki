# Densetsu no Stafy 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AVFJ-r0-09b45e8b4467bdc1.html)** · **[Save Format Map](Densetsu-no-Stafy-2-Save-map)**

- **Full Release Title:** Densetsu no Stafy 2 (Japan) (Virtual Console)
- **Game Code / Family:** `AVFJ` / `AVF`
- **Release Key:** `AVFJ-r0-09b45e8b4467bdc1`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AVFJ-r0-09b45e8b4467bdc1-boot.png) ![Loaded](screenshots/AVFJ-r0-09b45e8b4467bdc1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Densetsu no Stafy 2 Save Map](Densetsu-no-Stafy-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/densetsu-no-stafy-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`13` ASCII strings · `200` Shift-JIS runs · `3` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `87` ROM pointer tables (`≥32` entries, `8` `≥200`) · `9` relative `u32` TOCs · `168` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x22dd08`, `0x22ddd2`, `0x22def0`, `0x2e8680`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
