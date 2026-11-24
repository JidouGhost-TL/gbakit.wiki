# Power Pro Kun Pocket 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AP3J-r0-3a75c1ad9fc27375.html)** · **[Save Format Map](Power-Pro-Kun-Pocket-3-Save-map)**

- **Full Release Title:** Power Pro Kun Pocket 3 (Japan)
- **Game Code / Family:** `AP3J` / `AP3`
- **Release Key:** `AP3J-r0-3a75c1ad9fc27375`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AP3J-r0-3a75c1ad9fc27375-boot.png) ![Loaded](screenshots/AP3J-r0-3a75c1ad9fc27375-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Power Pro Kun Pocket 3 Save Map](Power-Pro-Kun-Pocket-3-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/power-pro-kun-pocket-3/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V110`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`22` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `100` ROM pointer tables (`≥32` entries, `9` `≥200`) · `4` relative `u32` TOCs · `401` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004344`, `0x004368`, `0x0043c8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00483c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x45d31e`, `0x45d326`, `0x45d33c`, `0x45d344`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
