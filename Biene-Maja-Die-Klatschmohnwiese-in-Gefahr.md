# Biene Maja, Die - Klatschmohnwiese in Gefahr

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKFX-r0-e079a782fc2d4c1e.html)** · **[Save Format Map](Biene-Maja-Die-Klatschmohnwiese-in-Gefahr-Save-map)**

- **Full Release Title:** Biene Maja, Die - Klatschmohnwiese in Gefahr (Germany)
- **Game Code / Family:** `BKFX` / `BKF`
- **Release Key:** `BKFX-r0-e079a782fc2d4c1e`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BKFX-r0-e079a782fc2d4c1e-boot.png) ![Loaded](screenshots/BKFX-r0-e079a782fc2d4c1e-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Biene Maja, Die - Klatschmohnwiese in Gefahr Save Map](Biene-Maja-Die-Klatschmohnwiese-in-Gefahr-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/biene-maja-die-klatschmohnwiese-in-gefahr/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`15` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `0` `≥200`) · `35` relative `u32` TOCs · `635` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x269ed8`
