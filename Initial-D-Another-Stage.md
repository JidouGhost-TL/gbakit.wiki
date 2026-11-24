# Initial D - Another Stage

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AINJ-r0-b1684b7d6a678189.html)** · **[Save Format Map](Initial-D-Another-Stage-Save-map)**

- **Full Release Title:** Initial D - Another Stage (Japan)
- **Game Code / Family:** `AINJ` / `AIN`
- **Release Key:** `AINJ-r0-b1684b7d6a678189`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AINJ-r0-b1684b7d6a678189-boot.png) ![Loaded](screenshots/AINJ-r0-b1684b7d6a678189-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Initial D - Another Stage Save Map](Initial-D-Another-Stage-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/initial-d-another-stage/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`18` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `2` `≥200`) · `2` relative `u32` TOCs · `541` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
