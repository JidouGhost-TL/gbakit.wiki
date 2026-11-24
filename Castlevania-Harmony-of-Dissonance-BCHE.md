# Castlevania - Harmony of Dissonance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCHE-r0-85e0a40de22783ba.html)** · **[Save Format Map](Castlevania-Harmony-of-Dissonance-BCHE-Save-map)**

- **Full Release Title:** Castlevania - Harmony of Dissonance (USA)
- **Game Code / Family:** `BCHE` / `BCH`
- **Release Key:** `BCHE-r0-85e0a40de22783ba`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Castlevania - Harmony of Dissonance Save Map](Castlevania-Harmony-of-Dissonance-BCHE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/castlevania-harmony-of-dissonance-bche/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` ASCII strings · `13` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `2` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `0` `≥200`) · `169` relative `u32` TOCs · `372` OAM metasprite hits · FourCC archives: `GAX2`, `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
