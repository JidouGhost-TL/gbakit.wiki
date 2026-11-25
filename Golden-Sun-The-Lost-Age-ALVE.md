# Golden Sun - The Lost Age

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALVE-r0-4199d82f845edf3e.html)** · **[Save Format Map](Golden-Sun-The-Lost-Age-ALVE-Save-map)**

- **Full Release Title:** Golden Sun - The Lost Age (USA, Europe)
- **Game Code / Family:** `ALVE` / `ALV`
- **Release Key:** `ALVE-r0-4199d82f845edf3e`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Golden Sun - The Lost Age Save Map](Golden-Sun-The-Lost-Age-ALVE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/golden-sun-the-lost-age-alve/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`62` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `3` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `2` `≥200`) · `2` relative `u32` TOCs · `207` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Static Password Lookup Table (`static_password_table`)
- **Static Password Table(s):** `0x79be8`
- **Password UI Strings:** `invalid password`, `contraseca`, `mot de passe`, `passwort`
