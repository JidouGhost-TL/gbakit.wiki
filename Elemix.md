# Elemix!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AEKJ-r0-647e501388b5216f.html)** · **[Save Format Map](Elemix-Save-map)**

- **Full Release Title:** Elemix! (Japan)
- **Game Code / Family:** `AEKJ` / `AEK`
- **Release Key:** `AEKJ-r0-647e501388b5216f`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AEKJ-r0-647e501388b5216f-boot.png) ![Loaded](screenshots/AEKJ-r0-647e501388b5216f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Elemix! Save Map](Elemix-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/elemix/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`108` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `3` `≥200`) · `4` relative `u32` TOCs · `588` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
