# Big Mutha Truckers

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B63P-r0-b76e6ef88ed63cf5.html)** · **[Save Format Map](Big-Mutha-Truckers-Save-map)**

- **Full Release Title:** Big Mutha Truckers (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `B63P` / `B63`
- **Release Key:** `B63P-r0-b76e6ef88ed63cf5`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B63P-r0-b76e6ef88ed63cf5-boot.png) ![Loaded](screenshots/B63P-r0-b76e6ef88ed63cf5-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Big Mutha Truckers Save Map](Big-Mutha-Truckers-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/big-mutha-truckers/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`134` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `1` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `4` `≥200`) · `0` relative `u32` TOCs · `206` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01e990`, `0x01eae0`, `0x01ebf8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02ed78`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1892f4`, `0x27b8e0`, `0x281e0c`, `0x296c86`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
