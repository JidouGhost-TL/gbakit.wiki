# Monster Gate

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ANFJ-r1-dbb092d781c69da1.html)** · **[Save Format Map](Monster-Gate-Save-map)**

- **Full Release Title:** Monster Gate (Japan) (Rev 1)
- **Game Code / Family:** `ANFJ` / `ANF`
- **Release Key:** `ANFJ-r1-dbb092d781c69da1`
- **Engine / SDK Community:** `comm-052`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ANFJ-r1-dbb092d781c69da1-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Monster Gate Save Map](Monster-Gate-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/monster-gate/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`36` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `3` `≥200`) · `8` relative `u32` TOCs · `508` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005048`, `0x0050a4`, `0x0051a0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0054b4`, `0x0078a4`, `0x0079d8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0024fc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0776e6`, `0x24493e`, `0x2695fa`, `0x7700ce`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
