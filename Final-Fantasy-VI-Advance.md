# Final Fantasy VI Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BZ6E-r0-1310f2ad3c13f544.html)** · **[Save Format Map](Final-Fantasy-VI-Advance-Save-map)**

- **Full Release Title:** Final Fantasy VI Advance (USA)
- **Game Code / Family:** `BZ6E` / `BZ6`
- **Release Key:** `BZ6E-r0-1310f2ad3c13f544`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Final Fantasy VI Advance Save Map](Final-Fantasy-VI-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-vi-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `7` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `4` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `27` ROM pointer tables (`≥32` entries, `6` `≥200`) · `132` relative `u32` TOCs · `161` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x239dae`, `0x290184`, `0x4eaef8`, `0x534910`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
