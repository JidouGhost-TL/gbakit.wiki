# Shrek - Hassle at the Castle

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AH4P-r0-4d57fc66d3f893e1.html)** · **[Save Format Map](Shrek-Hassle-at-the-Castle-AH4P-Save-map)**

- **Full Release Title:** Shrek - Hassle at the Castle (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AH4P` / `AH4`
- **Release Key:** `AH4P-r0-4d57fc66d3f893e1`
- **Engine / SDK Community:** `comm-037`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AH4P-r0-4d57fc66d3f893e1-boot.png) ![Loaded](screenshots/AH4P-r0-4d57fc66d3f893e1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shrek - Hassle at the Castle Save Map](Shrek-Hassle-at-the-Castle-AH4P-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/shrek-hassle-at-the-castle-ah4p/shrek-hassle-at-the-castle-ah4p.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shrek-hassle-at-the-castle-ah4p/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `18` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`6` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `22` · LZ77 `0x11/12`: `30` · Huffman `0x13`: `10` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `262` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x3aef4`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00a8e4`, `0x01a1cc`, `0x01a6f8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x031c6c`, `0x031cd0`, `0x031d40`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x032baa`, `0x0611e4`, `0x19c546`, `0x1f832e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
