# Santa Claus Jr. Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AXXP-r0-406f2984d829aeb8.html)** · **[Save Format Map](Santa-Claus-Jr-Advance-Save-map)**

- **Full Release Title:** Santa Claus Jr. Advance (Europe) (Beta)
- **Game Code / Family:** `AXXP` / `AXX`
- **Release Key:** `AXXP-r0-406f2984d829aeb8`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AXXP-r0-406f2984d829aeb8-boot.png) ![Loaded](screenshots/AXXP-r0-406f2984d829aeb8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Santa Claus Jr. Advance Save Map](Santa-Claus-Jr-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/santa-claus-jr-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`23` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `5` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `5` `≥200`) · `2` relative `u32` TOCs · `214` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
