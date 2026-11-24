# Metroid Fusion

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMTP-r0-a024ef6fa8ff1944.html)** · **[Save Format Map](Metroid-Fusion-AMTP-Save-map)**

- **Full Release Title:** Metroid Fusion (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AMTP` / `AMT`
- **Release Key:** `AMTP-r0-a024ef6fa8ff1944`
- **Engine / SDK Community:** `comm-047`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AMTP-r0-a024ef6fa8ff1944-boot.png) ![Loaded](screenshots/AMTP-r0-a024ef6fa8ff1944-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Metroid Fusion Save Map](Metroid-Fusion-AMTP-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/metroid-fusion-amtp/metroid-fusion-amtp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/metroid-fusion-amtp/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `8` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`11` ASCII strings · `4` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `11` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `149` ROM pointer tables (`≥32` entries, `10` `≥200`) · `0` relative `u32` TOCs · `472` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x07ee68`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x130b6a`, `0x1311b6`, `0x147990`, `0x15c330`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
