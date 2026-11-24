# Megaman Zero 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A62E-r0-4bb8b71ca8d50b5a.html)** · **[Save Format Map](Megaman-Zero-2-A62E-Save-map)**

- **Full Release Title:** Megaman Zero 2 (USA)
- **Game Code / Family:** `A62E` / `A62`
- **Release Key:** `A62E-r0-4bb8b71ca8d50b5a`
- **Engine / SDK Community:** `comm-021`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Megaman Zero 2 Save Map](Megaman-Zero-2-A62E-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-zero-2-a62e/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x25) (`77` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `33` · Huffman `0x13`: `7` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `79` ROM pointer tables (`≥32` entries, `7` `≥200`) · `9` relative `u32` TOCs · `335` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0016fc`, `0x001808`, `0x0018cc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001324`, `0x001c40`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x159aba`, `0x1911f2`, `0x1b8db6`, `0x2c2408`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
