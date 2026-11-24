# Famicom Mini - Dai-2-ji Super Robot Taisen

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FSRJ-r0-c8e9944efdee407c.html)** · **[Save Format Map](Famicom-Mini-Dai-2-ji-Super-Robot-Taisen-Save-map)**

- **Full Release Title:** Famicom Mini - Dai-2-ji Super Robot Taisen (Japan) (Promo)
- **Game Code / Family:** `FSRJ` / `FSR`
- **Release Key:** `FSRJ-r0-c8e9944efdee407c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FSRJ-r0-c8e9944efdee407c-boot.png) ![Loaded](screenshots/FSRJ-r0-c8e9944efdee407c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini - Dai-2-ji Super Robot Taisen Save Map](Famicom-Mini-Dai-2-ji-Super-Robot-Taisen-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-dai-2-ji-super-robot-taisen/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `3` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `465` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
