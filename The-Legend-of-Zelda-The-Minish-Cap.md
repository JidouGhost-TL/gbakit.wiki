# The Legend of Zelda - The Minish Cap

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZCE-r0-bedc74df62755f70.html)** · **[Save Format Map](The-Legend-of-Zelda-The-Minish-Cap-Save-map)**

- **Full Release Title:** The Legend of Zelda - The Minish Cap (USA)
- **Game Code / Family:** `AZCE` / `AZC`
- **Release Key:** `AZCE-r0-bedc74df62755f70`
- **Engine / SDK Community:** `comm-021`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[The Legend of Zelda - The Minish Cap Save Map](The-Legend-of-Zelda-The-Minish-Cap-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/the-legend-of-zelda-the-minish-cap/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x25) (`68` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `7` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `77` ROM pointer tables (`≥32` entries, `2` `≥200`) · `8` relative `u32` TOCs · `269` OAM metasprite hits

### Verified ROM Offsets & Notes (Inti Creates / Capcom · Action-Platformer)

- **Verified Text Encoding:** Custom 1-byte charmap (0x00=' ', 0x0B='A', 0x25='a', 0xEB='\'', 0xF0 0xE9 0xFF=end/control)
- **Sample Text Offset:** `0x2BA77D`
- **Sample Decoded Text:** `y<F0><E9><FF>Abort and escape mission<F0><E9><FF>Press A button to Escape<F0><E9><FF>You`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
