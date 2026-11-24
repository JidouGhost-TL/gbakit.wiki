# Shaman King - Master of Spirits

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSOP-r0-3a54c26a185ed113.html)** · **[Save Format Map](Shaman-King-Master-of-Spirits-Save-map)**

- **Full Release Title:** Shaman King - Master of Spirits (Europe) (En,Fr,De)
- **Game Code / Family:** `BSOP` / `BSO`
- **Release Key:** `BSOP-r0-3a54c26a185ed113`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BSOP-r0-3a54c26a185ed113-boot.png) ![Loaded](screenshots/BSOP-r0-3a54c26a185ed113-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shaman King - Master of Spirits Save Map](Shaman-King-Master-of-Spirits-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/shaman-king-master-of-spirits/shaman-king-master-of-spirits.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shaman-king-master-of-spirits/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `47` · **Caller Chains:** `5` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,474` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `134` ROM pointer tables (`≥32` entries, `7` `≥200`) · `67` relative `u32` TOCs · `459` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x9c8f84` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x779160`, `0x7978d8`, `0x854d4c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x6ceb94`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x779170`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x9c401c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
