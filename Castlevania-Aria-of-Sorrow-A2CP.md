# Castlevania - Aria of Sorrow

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2CP-r0-5e53bad137852c55.html)** · **[Save Format Map](Castlevania-Aria-of-Sorrow-A2CP-Save-map)**

- **Full Release Title:** Castlevania - Aria of Sorrow (Europe) (En,Fr,De)
- **Game Code / Family:** `A2CP` / `A2C`
- **Release Key:** `A2CP-r0-5e53bad137852c55`
- **Engine / SDK Community:** `comm-048`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A2CP-r0-5e53bad137852c55-boot.png) ![Loaded](screenshots/A2CP-r0-5e53bad137852c55-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Castlevania - Aria of Sorrow Save Map](Castlevania-Aria-of-Sorrow-A2CP-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/castlevania-aria-of-sorrow-a2cp/castlevania-aria-of-sorrow-a2cp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/castlevania-aria-of-sorrow-a2cp/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `5` · **Caller Chains:** `4` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`3,604` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `35` ROM pointer tables (`≥32` entries, `4` `≥200`) · `2` relative `u32` TOCs · `161` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0d7a84`, `0x0d7ab0`, `0x0d7d10` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0d7e24`, `0x5eed30`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x29f37c`, `0x2bb4c4`, `0x2e76e6`, `0x2ea5f4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
