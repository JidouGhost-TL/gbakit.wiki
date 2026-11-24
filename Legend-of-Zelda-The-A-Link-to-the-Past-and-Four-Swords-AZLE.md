# Legend of Zelda, The - A Link to the Past & Four Swords

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZLE-r0-f328f8f07d736288.html)** · **[Save Format Map](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-AZLE-Save-map)**

- **Full Release Title:** Legend of Zelda, The - A Link to the Past & Four Swords (USA)
- **Game Code / Family:** `AZLE` / `AZL`
- **Release Key:** `AZLE-r0-f328f8f07d736288`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Legend of Zelda, The - A Link to the Past & Four Swords Save Map](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-AZLE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/legend-of-zelda-the-a-link-to-the-past-and-four-swords-azle/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `8` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1923` · RLE (`0x30`): `0` · Compressed Pointer Tables: `5` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`416` ASCII strings · `2` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `61` ROM pointer tables (`≥32` entries, `16` `≥200`) · `38` relative `u32` TOCs · `145` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00c4c0`, `0x00c53c`, `0x00c568` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00c8c8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x202dde`, `0x25d414`, `0x278f46`, `0x27c496` · ARM SWI 0x25 (`0xEF000025`): `0x63b188`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
