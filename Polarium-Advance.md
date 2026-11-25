# Polarium Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BIIE-r0-f03f192ea9ceb7dd.html)** · **[Save Format Map](Polarium-Advance-Save-map)**

- **Full Release Title:** Polarium Advance (USA)
- **Game Code / Family:** `BIIE` / `BII`
- **Release Key:** `BIIE-r0-f03f192ea9ceb7dd`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `Flash 512K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Polarium Advance Save Map](Polarium-Advance-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/polarium-advance/polarium-advance.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/polarium-advance/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `10` · **Caller Chains:** `0` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `2` relative `u32` TOCs · `193` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_512K`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`
