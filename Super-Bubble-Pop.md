# Super Bubble Pop

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AVZP-r0-112e947f0f677167.html)** · **[Save Format Map](Super-Bubble-Pop-Save-map)**

- **Full Release Title:** Super Bubble Pop (Europe) (En,Fr,De,Es,It,Nl,Pt,Sv)
- **Game Code / Family:** `AVZP` / `AVZ`
- **Release Key:** `AVZP-r0-112e947f0f677167`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AVZP-r0-112e947f0f677167-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Bubble Pop Save Map](Super-Bubble-Pop-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/super-bubble-pop/super-bubble-pop.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-bubble-pop/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `8` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`231` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `4` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `1` `≥200`) · `70` relative `u32` TOCs · `108` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x143b46`, `0x1e310a`, `0x20449c`, `0x23c2d2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
