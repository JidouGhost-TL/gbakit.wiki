# Fire Pro Wrestling 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFYE-r0-47ee453a65644fab.html)** · **[Save Format Map](Fire-Pro-Wrestling-2-Save-map)**

- **Full Release Title:** Fire Pro Wrestling 2 (USA)
- **Game Code / Family:** `AFYE` / `AFY`
- **Release Key:** `AFYE-r0-47ee453a65644fab`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AFYE-r0-47ee453a65644fab-boot.png) ![Loaded](screenshots/AFYE-r0-47ee453a65644fab-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Fire Pro Wrestling 2 Save Map](Fire-Pro-Wrestling-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/fire-pro-wrestling-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `698` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V126`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,000` ASCII strings · `13` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `25` · LZ77 `0x11/12`: `62` · Huffman `0x13`: `13` · RLE `0x14/15`: `25`
- **Scene & Packaging Footprint:** `25` ROM pointer tables (`≥32` entries, `5` `≥200`) · `38` relative `u32` TOCs · `204` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x028314`, `0x0283f4`, `0x033ba8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x042008`, `0x042fa8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ccf64`, `0x0cf28e`, `0x0cfb04`, `0x0d276e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
