# Sonic Battle

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSBE-r0-536c7d7bdb37862c.html)** · **[Save Format Map](Sonic-Battle-Save-map)**

- **Full Release Title:** Sonic Battle (USA) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `BSBE` / `BSB`
- **Release Key:** `BSBE-r0-536c7d7bdb37862c`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `Flash 512K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sonic Battle Save Map](Sonic-Battle-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-battle/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `446` · RLE (`0x30`): `0` · Compressed Pointer Tables: `16` · SDK Save Tags: `FLASH512_V131`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`3` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `31` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `10` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `46` ROM pointer tables (`≥32` entries, `10` `≥200`) · `2` relative `u32` TOCs · `317` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x017a70`, `0x018720`, `0x01874c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x018c04`, `0x018df8`, `0x018e5c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04a5be`, `0x11f688`, `0x12066c`, `0x1990fc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
