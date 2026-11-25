# Sonic Advance 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AS2E-r0-f2b7a3329401a027.html)** · **[Save Format Map](Sonic-Advance-2-AS2E-Save-map)**

- **Full Release Title:** Sonic Advance 2 (USA)
- **Game Code / Family:** `AS2E` / `AS2`
- **Release Key:** `AS2E-r0-f2b7a3329401a027`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sonic Advance 2 Save Map](Sonic-Advance-2-AS2E-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-advance-2-as2e/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`397` ASCII strings · `10` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `1` `≥200`) · `23` relative `u32` TOCs · `336` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `contraseña`, `mot de passe`, `passwort`
