# Star Wars - Episode III - Revenge of the Sith

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BE3E-r0-04f247311ad968e2.html)** · **[Save Format Map](Star-Wars-Episode-III-Revenge-of-the-Sith-Save-map)**

- **Full Release Title:** Star Wars - Episode III - Revenge of the Sith (USA) (En,Fr,Es)
- **Game Code / Family:** `BE3E` / `BE3`
- **Release Key:** `BE3E-r0-04f247311ad968e2`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BE3E-r0-04f247311ad968e2-boot.png) ![Loaded](screenshots/BE3E-r0-04f247311ad968e2-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Star Wars - Episode III - Revenge of the Sith Save Map](Star-Wars-Episode-III-Revenge-of-the-Sith-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/star-wars-episode-iii-revenge-of-the-sith/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `73` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`3,695` ASCII strings · `46` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `29` · Huffman `0x13`: `12` · RLE `0x14/15`: `24`
- **Scene & Packaging Footprint:** `62` ROM pointer tables (`≥32` entries, `8` `≥200`) · `58` relative `u32` TOCs · `396` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x133902`, `0x136bfe`, `0x13ca60`, `0x1b96d0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
