# Tony Hawk's Pro Skater 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AT3F-r0-6e6ba7257df4ba98.html)** · **[Save Format Map](Tony-Hawks-Pro-Skater-3-Save-map)**

- **Full Release Title:** Tony Hawk's Pro Skater 3 (France)
- **Game Code / Family:** `AT3F` / `AT3`
- **Release Key:** `AT3F-r0-6e6ba7257df4ba98`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AT3F-r0-6e6ba7257df4ba98-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tony Hawk's Pro Skater 3 Save Map](Tony-Hawks-Pro-Skater-3-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/tony-hawks-pro-skater-3/tony-hawks-pro-skater-3.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tony-hawks-pro-skater-3/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `7` · **Caller Chains:** `6` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`315` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `2` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `34` ROM pointer tables (`≥32` entries, `4` `≥200`) · `53` relative `u32` TOCs · `363` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x027144`, `0x0273f8`, `0x02775c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0277f8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x178268`, `0x1783d0`, `0x1b3902`, `0x1d62ac`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
