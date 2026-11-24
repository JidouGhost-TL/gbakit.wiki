# Shaman King Card Game - Chou Senjiryakketsu 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKAJ-r0-be5421eda8eac576.html)** · **[Save Format Map](Shaman-King-Card-Game-Chou-Senjiryakketsu-2-Save-map)**

- **Full Release Title:** Shaman King Card Game - Chou Senjiryakketsu 2 (Japan)
- **Game Code / Family:** `AKAJ` / `AKA`
- **Release Key:** `AKAJ-r0-be5421eda8eac576`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AKAJ-r0-be5421eda8eac576-boot.png) ![Loaded](screenshots/AKAJ-r0-be5421eda8eac576-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shaman King Card Game - Chou Senjiryakketsu 2 Save Map](Shaman-King-Card-Game-Chou-Senjiryakketsu-2-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/shaman-king-card-game-chou-senjiryakketsu-2/shaman-king-card-game-chou-senjiryakketsu-2.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shaman-king-card-game-chou-senjiryakketsu-2/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `40` · **Caller Chains:** `7` · **Python-Verified Checksums:** `4`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `664` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `SRAM_V112`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`26` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `12` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `7` `≥200`) · `72` relative `u32` TOCs · `291` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001d88`, `0x001e0c`, `0x001e38` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0021a8`, `0x5c991c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x060d0a`, `0x060ff2`, `0x080f94`, `0x091b66`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
