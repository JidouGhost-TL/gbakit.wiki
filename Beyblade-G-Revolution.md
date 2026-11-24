# Beyblade G-Revolution

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BB2E-r0-c4a568adc896bace.html)** · **[Save Format Map](Beyblade-G-Revolution-Save-map)**

- **Full Release Title:** Beyblade G-Revolution (USA)
- **Game Code / Family:** `BB2E` / `BB2`
- **Release Key:** `BB2E-r0-c4a568adc896bace`
- **Engine / SDK Community:** `comm-017`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Beyblade G-Revolution Save Map](Beyblade-G-Revolution-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/beyblade-g-revolution/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `214` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`8,410` ASCII strings · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `0` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `21` `≥200`) · `9` relative `u32` TOCs · `264` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x06f3cc`, `0x06f408`, `0x06f534` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x06f770`, `0x06f8a0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x008338`, `0x0bdbcc`, `0x0ca426`, `0x0cf2e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
