# Animal Mania - Dokidoki Aishou Check

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AANJ-r0-291e6d7c397ac047.html)** · **[Save Format Map](Animal-Mania-Dokidoki-Aishou-Check-Save-map)**

- **Full Release Title:** Animal Mania - Dokidoki Aishou Check (Japan)
- **Game Code / Family:** `AANJ` / `AAN`
- **Release Key:** `AANJ-r0-291e6d7c397ac047`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AANJ-r0-291e6d7c397ac047-boot.png) ![Loaded](screenshots/AANJ-r0-291e6d7c397ac047-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Animal Mania - Dokidoki Aishou Check Save Map](Animal-Mania-Dokidoki-Aishou-Check-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/animal-mania-dokidoki-aishou-check/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`8` ASCII strings · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `34` · LZ77 `0x11/12`: `49` · Huffman `0x13`: `10` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `8` `≥200`) · `0` relative `u32` TOCs · `239` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x007088`, `0x007254`, `0x0072a4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0077d8`, `0x007a98`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cd3cc`, `0x0d6a8e`, `0x0e38b6`, `0x1e19fe`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
