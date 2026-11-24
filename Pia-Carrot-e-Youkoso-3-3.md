# Pia Carrot e Youkoso!! 3.3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BP3J-r0-493c8a402f4edb92.html)** · **[Save Format Map](Pia-Carrot-e-Youkoso-3-3-Save-map)**

- **Full Release Title:** Pia Carrot e Youkoso!! 3.3 (Japan)
- **Game Code / Family:** `BP3J` / `BP3`
- **Release Key:** `BP3J-r0-493c8a402f4edb92`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BP3J-r0-493c8a402f4edb92-boot.png) ![Loaded](screenshots/BP3J-r0-493c8a402f4edb92-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pia Carrot e Youkoso!! 3.3 Save Map](Pia-Carrot-e-Youkoso-3-3-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pia-carrot-e-youkoso-3-3/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `661` ROM pointer tables (`≥32` entries, `4` `≥200`) · `14` relative `u32` TOCs · `177` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000744`, `0x00078c`, `0x0009e8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000afc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0279f0`, `0x2cae60`, `0x311c9a`, `0x323210`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
