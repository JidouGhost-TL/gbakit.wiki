# Hatena Satena

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHSJ-r0-88b5a70aa7357bc8.html)** · **[Save Format Map](Hatena-Satena-Save-map)**

- **Full Release Title:** Hatena Satena (Japan)
- **Game Code / Family:** `AHSJ` / `AHS`
- **Release Key:** `AHSJ-r0-88b5a70aa7357bc8`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AHSJ-r0-88b5a70aa7357bc8-boot.png) ![Loaded](screenshots/AHSJ-r0-88b5a70aa7357bc8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hatena Satena Save Map](Hatena-Satena-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/hatena-satena/hatena-satena.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hatena-satena/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `19` · **Caller Chains:** `7` · **Python-Verified Checksums:** `2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`2` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `25` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `13` · RLE `0x14/15`: `24`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `7` `≥200`) · `88` relative `u32` TOCs · `321` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x039444`, `0x039570`, `0x03c378` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x04eaf8`, `0x04ed10`, `0x04ee70`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05198e`, `0x13a6d2`, `0x13be04`, `0x13f684`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
