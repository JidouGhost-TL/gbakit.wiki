# Klonoa - Empire of Dreams

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKTE-r0-7fe0b833376b560b.html)** · **[Save Format Map](Klonoa-Empire-of-Dreams-BKTE-Save-map)**

- **Full Release Title:** Klonoa - Empire of Dreams (USA)
- **Game Code / Family:** `BKTE` / `BKT`
- **Release Key:** `BKTE-r0-7fe0b833376b560b`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Klonoa - Empire of Dreams Save Map](Klonoa-Empire-of-Dreams-BKTE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/klonoa-empire-of-dreams-bkte/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `24` · LZ77 `0x11/12`: `33` · Huffman `0x13`: `5` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `3` `≥200`) · `11` relative `u32` TOCs · `121` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
