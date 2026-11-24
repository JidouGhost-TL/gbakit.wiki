# SEGA Rally Championship

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AYLE-r0-f1f5c54f4a6c5092.html)** · **[Save Format Map](SEGA-Rally-Championship-Save-map)**

- **Full Release Title:** SEGA Rally Championship (USA)
- **Game Code / Family:** `AYLE` / `AYL`
- **Release Key:** `AYLE-r0-f1f5c54f4a6c5092`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[SEGA Rally Championship Save Map](SEGA-Rally-Championship-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sega-rally-championship/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`17` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `12` · RLE `0x14/15`: `28`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `14` `≥200`) · `150` relative `u32` TOCs · `440` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004b30`, `0x004bac`, `0x004bd8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x004f34`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b3718`, `0x12ee64`, `0x1448f8`, `0x163c38`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
