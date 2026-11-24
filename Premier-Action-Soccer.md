# Premier Action Soccer

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BAQP-r0-3160bd19a4794fe1.html)** · **[Save Format Map](Premier-Action-Soccer-Save-map)**

- **Full Release Title:** Premier Action Soccer (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BAQP` / `BAQ`
- **Release Key:** `BAQP-r0-3160bd19a4794fe1`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BAQP-r0-3160bd19a4794fe1-boot.png) ![Loaded](screenshots/BAQP-r0-3160bd19a4794fe1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Premier Action Soccer Save Map](Premier-Action-Soccer-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/premier-action-soccer/premier-action-soccer.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/premier-action-soccer/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `6` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`30` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `1` `≥200`) · `37` relative `u32` TOCs · `196` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
