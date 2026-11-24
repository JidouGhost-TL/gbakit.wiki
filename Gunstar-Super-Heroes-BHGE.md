# Gunstar Super Heroes

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BHGE-r0-e47c574d43716466.html)** · **[Save Format Map](Gunstar-Super-Heroes-BHGE-Save-map)**

- **Full Release Title:** Gunstar Super Heroes (USA)
- **Game Code / Family:** `BHGE` / `BHG`
- **Release Key:** `BHGE-r0-e47c574d43716466`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Gunstar Super Heroes Save Map](Gunstar-Super-Heroes-BHGE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/gunstar-super-heroes-bhge/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`3` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `33` · LZ77 `0x11/12`: `29` · Huffman `0x13`: `8` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `70` ROM pointer tables (`≥32` entries, `22` `≥200`) · `18` relative `u32` TOCs · `428` OAM metasprite hits

### Verified ROM Offsets & Notes (Treasure · Run-and-Gun)

- **Verified Text Encoding:** Dual Plain ASCII HUD strings (0x8C67F) + UTF-16LE dialogue/story strings (0x5827D4)
- **Sample ASCII HUD Offset:** `0x08C67F`
- **Sample UTF-16LE Offset:** `0x5827D4`
- **Sample UTF-16LE Text:** `Gunstar Heroes.\x00But nothing else`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
