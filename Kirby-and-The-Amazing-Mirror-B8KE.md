# Kirby & The Amazing Mirror

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B8KE-r0-0f3603575e7dec26.html)** · **[Save Format Map](Kirby-and-The-Amazing-Mirror-B8KE-Save-map)**

- **Full Release Title:** Kirby & The Amazing Mirror (USA)
- **Game Code / Family:** `B8KE` / `B8K`
- **Release Key:** `B8KE-r0-0f3603575e7dec26`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kirby & The Amazing Mirror Save Map](Kirby-and-The-Amazing-Mirror-B8KE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kirby-and-the-amazing-mirror-b8ke/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`9` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `5` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `46` ROM pointer tables (`≥32` entries, `16` `≥200`) · `6` relative `u32` TOCs · `291` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
