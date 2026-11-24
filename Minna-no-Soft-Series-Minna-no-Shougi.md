# Minna no Soft Series - Minna no Shougi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSGJ-r1-de777bc42749a9b9.html)** · **[Save Format Map](Minna-no-Soft-Series-Minna-no-Shougi-Save-map)**

- **Full Release Title:** Minna no Soft Series - Minna no Shougi (Japan) (Rev 1)
- **Game Code / Family:** `BSGJ` / `BSG`
- **Release Key:** `BSGJ-r1-de777bc42749a9b9`
- **Engine / SDK Community:** `comm-057`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BSGJ-r1-de777bc42749a9b9-boot.png) ![Loaded](screenshots/BSGJ-r1-de777bc42749a9b9-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Minna no Soft Series - Minna no Shougi Save Map](Minna-no-Soft-Series-Minna-no-Shougi-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/minna-no-soft-series-minna-no-shougi/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `22` · LZ77 `0x11/12`: `48` · Huffman `0x13`: `10` · RLE `0x14/15`: `42`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `0` `≥200`) · `19` relative `u32` TOCs · `75` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00535c`, `0x00544c`, `0x0054b4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005868`, `0x005b40`, `0x005ba4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04867e`, `0x0c48c0`, `0x133188`, `0x15fe2a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
