# Densetsu no Stafy 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3DJ-r0-8a7eff8a20319a96.html)** · **[Save Format Map](Densetsu-no-Stafy-3-Save-map)**

- **Full Release Title:** Densetsu no Stafy 3 (Japan)
- **Game Code / Family:** `B3DJ` / `B3D`
- **Release Key:** `B3DJ-r0-8a7eff8a20319a96`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Densetsu no Stafy 3 Save Map](Densetsu-no-Stafy-3-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/densetsu-no-stafy-3/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`28` ASCII strings · `200` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `86` ROM pointer tables (`≥32` entries, `5` `≥200`) · `20` relative `u32` TOCs · `241` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000850`, `0x0008dc`, `0x000bc0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000958`, `0x0009c0`, `0x000a44`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x17ab02`, `0x3273d6`, `0x34fd82`, `0x37bce6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
