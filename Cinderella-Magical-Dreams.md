# Cinderella - Magical Dreams

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCDP-r0-7d8f07b7b1ecec94.html)** · **[Save Format Map](Cinderella-Magical-Dreams-Save-map)**

- **Full Release Title:** Cinderella - Magical Dreams (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BCDP` / `BCD`
- **Release Key:** `BCDP-r0-7d8f07b7b1ecec94`
- **Engine / SDK Community:** `comm-020`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BCDP-r0-7d8f07b7b1ecec94-boot.png) ![Loaded](screenshots/BCDP-r0-7d8f07b7b1ecec94-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Cinderella - Magical Dreams Save Map](Cinderella-Magical-Dreams-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/cinderella-magical-dreams/cinderella-magical-dreams.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/cinderella-magical-dreams/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `18` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`117` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `5` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `1` ROM pointer tables (`≥32` entries, `0` `≥200`) · `90` relative `u32` TOCs · `156` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2526ac`, `0x3a3ca0`, `0x486880`, `0x489162`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
