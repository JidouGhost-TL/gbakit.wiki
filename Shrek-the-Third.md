# Shrek the Third

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3HP-r0-af16c5e72fbb47d2.html)** · **[Save Format Map](Shrek-the-Third-Save-map)**

- **Full Release Title:** Shrek the Third (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `B3HP` / `B3H`
- **Release Key:** `B3HP-r0-af16c5e72fbb47d2`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B3HP-r0-af16c5e72fbb47d2-boot.png) ![Loaded](screenshots/B3HP-r0-af16c5e72fbb47d2-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shrek the Third Save Map](Shrek-the-Third-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/shrek-the-third/shrek-the-third.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shrek-the-third/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `13` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`158` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `3` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `5` `≥200`) · `137` relative `u32` TOCs · `229` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x02a780`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1ffc0c`, `0x264c1e`, `0x2a691a`, `0x40e01c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
