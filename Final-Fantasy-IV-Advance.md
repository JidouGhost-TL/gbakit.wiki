# Final Fantasy IV Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BZ4E-r0-fdc7a48c4cf22746.html)** · **[Save Format Map](Final-Fantasy-IV-Advance-Save-map)**

- **Full Release Title:** Final Fantasy IV Advance (USA)
- **Game Code / Family:** `BZ4E` / `BZ4`
- **Release Key:** `BZ4E-r0-fdc7a48c4cf22746`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BZ4E-r0-fdc7a48c4cf22746-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Final Fantasy IV Advance Save Map](Final-Fantasy-IV-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-iv-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `8` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`60` ASCII strings · `48` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `37` · Huffman `0x13`: `1` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `9` `≥200`) · `135` relative `u32` TOCs · `179` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x106008` · `0x106058`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0f8e58`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d20fc`, `0x11d6b6`, `0x166140`, `0x1f3a44`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
