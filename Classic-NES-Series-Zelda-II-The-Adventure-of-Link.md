# Classic NES Series - Zelda II - The Adventure of Link

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FLBE-r0-732560be6c6957b8.html)** · **[Save Format Map](Classic-NES-Series-Zelda-II-The-Adventure-of-Link-Save-map)**

- **Full Release Title:** Classic NES Series - Zelda II - The Adventure of Link (USA, Europe)
- **Game Code / Family:** `FLBE` / `FLB`
- **Release Key:** `FLBE-r0-732560be6c6957b8`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FLBE-r0-732560be6c6957b8-boot.png) ![Loaded](screenshots/FLBE-r0-732560be6c6957b8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Classic NES Series - Zelda II - The Adventure of Link Save Map](Classic-NES-Series-Zelda-II-The-Adventure-of-Link-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/classic-nes-series-zelda-ii-the-adventure-of-link/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `5` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `797` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a8750`, `0x0afc28`, `0x0e9502`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
