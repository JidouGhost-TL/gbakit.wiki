# Tony Hawk's American Sk8land

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BH9P-r0-dfb8d1c8d7f03c8d.html)** · **[Save Format Map](Tony-Hawks-American-Sk8land-BH9P-Save-map)**

- **Full Release Title:** Tony Hawk's American Sk8land (Europe)
- **Game Code / Family:** `BH9P` / `BH9`
- **Release Key:** `BH9P-r0-dfb8d1c8d7f03c8d`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tony Hawk's American Sk8land Save Map](Tony-Hawks-American-Sk8land-BH9P-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tony-hawks-american-sk8land-bh9p/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`654` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `98` ROM pointer tables (`≥32` entries, `3` `≥200`) · `58` relative `u32` TOCs · `392` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x04c9a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4d8d24`, `0x51aca8`, `0x521cf0`, `0x5465bc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
