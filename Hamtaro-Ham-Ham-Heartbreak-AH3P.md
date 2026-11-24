# Hamtaro - Ham-Ham Heartbreak

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AH3P-r0-401968322b324538.html)** · **[Save Format Map](Hamtaro-Ham-Ham-Heartbreak-AH3P-Save-map)**

- **Full Release Title:** Hamtaro - Ham-Ham Heartbreak (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AH3P` / `AH3`
- **Release Key:** `AH3P-r0-401968322b324538`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AH3P-r0-401968322b324538-boot.png) ![Loaded](screenshots/AH3P-r0-401968322b324538-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hamtaro - Ham-Ham Heartbreak Save Map](Hamtaro-Ham-Ham-Heartbreak-AH3P-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/hamtaro-ham-ham-heartbreak-ah3p/hamtaro-ham-ham-heartbreak-ah3p.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hamtaro-ham-ham-heartbreak-ah3p/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `11` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`4` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `60` · LZ77 `0x11/12`: `57` · Huffman `0x13`: `4` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `57` ROM pointer tables (`≥32` entries, `6` `≥200`) · `0` relative `u32` TOCs · `228` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x011198`, `0x0111cc`, `0x011460` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x011458`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x27ca30`, `0x2ab664`, `0x2c2e2e`, `0x30ff20`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
