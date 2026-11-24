# Final Fantasy Tactics Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFXE-r0-43fc8204c6dceee5.html)** · **[Save Format Map](Final-Fantasy-Tactics-Advance-Save-map)**

- **Full Release Title:** Final Fantasy Tactics Advance (USA)
- **Game Code / Family:** `AFXE` / `AFX`
- **Release Key:** `AFXE-r0-43fc8204c6dceee5`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AFXE-r0-43fc8204c6dceee5-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Final Fantasy Tactics Advance Save Map](Final-Fantasy-Tactics-Advance-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/final-fantasy-tactics-advance/final-fantasy-tactics-advance.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-tactics-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `781` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH512_V130`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`21` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `1` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `62` ROM pointer tables (`≥32` entries, `18` `≥200`) · `37` relative `u32` TOCs · `214` OAM metasprite hits

### Verified ROM Offsets & Notes (Square Enix · Tactical RPG)

- **Verified Text Encoding:** Compressed dialogue banks (BIOS LZ77 + custom dictionary/Huffman) with VWF width table
- **VWF Width Table:** `0x98D318`
- **VWF Widths Sample (px):** `[3, 6, 6, 3, 3, 3, 2, 2, 3, 3, 6, 4]`
- **Large Pointer Table:** `0x0319A0` (257 entries)
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x241c34`, `0x272b66`, `0x278fa8`, `0x29e634`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
