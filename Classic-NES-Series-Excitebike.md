# Classic NES Series - Excitebike

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FEBE-r0-6c89e0e30f355a47.html)** · **[Save Format Map](Classic-NES-Series-Excitebike-Save-map)**

- **Full Release Title:** Classic NES Series - Excitebike (USA, Europe)
- **Game Code / Family:** `FEBE` / `FEB`
- **Release Key:** `FEBE-r0-6c89e0e30f355a47`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FEBE-r0-6c89e0e30f355a47-boot.png) ![Loaded](screenshots/FEBE-r0-6c89e0e30f355a47-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Classic NES Series - Excitebike Save Map](Classic-NES-Series-Excitebike-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/classic-nes-series-excitebike/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `23` · Huffman `0x13`: `11` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `42` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x035424`, `0x072b74`, `0x09e0a6`, `0x0a1f5c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
