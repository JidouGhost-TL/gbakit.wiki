# Karnaaj Rally

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AYKE-r0-524502fd1c66112c.html)** · **[Save Format Map](Karnaaj-Rally-Save-map)**

- **Full Release Title:** Karnaaj Rally (USA, Europe)
- **Game Code / Family:** `AYKE` / `AYK`
- **Release Key:** `AYKE-r0-524502fd1c66112c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AYKE-r0-524502fd1c66112c-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Karnaaj Rally Save Map](Karnaaj-Rally-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/karnaaj-rally/karnaaj-rally.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/karnaaj-rally/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `2` · **Caller Chains:** `0` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`340` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `12` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `62` ROM pointer tables (`≥32` entries, `0` `≥200`) · `21` relative `u32` TOCs · `720` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_512K`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ0123456789?` @ `0x3176c`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f67e8`, `0x0f6844`, `0x0f68ba`, `0x23efae`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
