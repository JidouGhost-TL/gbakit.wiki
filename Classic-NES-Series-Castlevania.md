# Classic NES Series - Castlevania

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FADE-r0-9e2b1feed479e904.html)** · **[Save Format Map](Classic-NES-Series-Castlevania-Save-map)**

- **Full Release Title:** Classic NES Series - Castlevania (USA)
- **Game Code / Family:** `FADE` / `FAD`
- **Release Key:** `FADE-r0-9e2b1feed479e904`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Classic NES Series - Castlevania Save Map](Classic-NES-Series-Castlevania-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/classic-nes-series-castlevania/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `6` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `57` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x025cb2`, `0x05cd0a`, `0x069f26`, `0x074d48`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
