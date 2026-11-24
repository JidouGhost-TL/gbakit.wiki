# Strawberry Shortcake - Ice Cream Island - Riding Camp

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B35P-r0-2838e25bb43b95f3.html)** · **[Save Format Map](Strawberry-Shortcake-Ice-Cream-Island-Riding-Camp-Save-map)**

- **Full Release Title:** Strawberry Shortcake - Ice Cream Island - Riding Camp (Europe) (En,Fr,De,Es,It,Nl,Pt,Da)
- **Game Code / Family:** `B35P` / `B35`
- **Release Key:** `B35P-r0-2838e25bb43b95f3`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B35P-r0-2838e25bb43b95f3-boot.png) ![Loaded](screenshots/B35P-r0-2838e25bb43b95f3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Strawberry Shortcake - Ice Cream Island - Riding Camp Save Map](Strawberry-Shortcake-Ice-Cream-Island-Riding-Camp-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/strawberry-shortcake-ice-cream-island-riding-camp/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`116` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `1` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `390` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0093a4`, `0x0096b4`, `0x009f9c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00a27c`, `0x2fb35c`, `0x2fc018`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x240a88`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x299048`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1ab2a8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1af44c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x2f5dfc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x75eae8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b966e`, `0x0eed00`, `0x3279ae`, `0x41e894`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
