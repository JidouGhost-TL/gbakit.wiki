# Magical Quest 2 Starring Mickey & Minnie

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AQMP-r0-ae345b5fa10a1a5e.html)** · **[Save Format Map](Magical-Quest-2-Starring-Mickey-and-Minnie-AQMP-Save-map)**

- **Full Release Title:** Magical Quest 2 Starring Mickey & Minnie (Europe) (En,Fr,De)
- **Game Code / Family:** `AQMP` / `AQM`
- **Release Key:** `AQMP-r0-ae345b5fa10a1a5e`
- **Engine / SDK Community:** `comm-040`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AQMP-r0-ae345b5fa10a1a5e-boot.png) ![Loaded](screenshots/AQMP-r0-ae345b5fa10a1a5e-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Magical Quest 2 Starring Mickey & Minnie Save Map](Magical-Quest-2-Starring-Mickey-and-Minnie-AQMP-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/magical-quest-2-starring-mickey-and-minnie-aqmp/magical-quest-2-starring-mickey-and-minnie-aqmp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/magical-quest-2-starring-mickey-and-minnie-aqmp/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`13` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `5` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `37` ROM pointer tables (`≥32` entries, `5` `≥200`) · `1` relative `u32` TOCs · `137` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0090e8`, `0x00926c`, `0x0092ec` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x009264`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f8098`, `0x12c1fa`, `0x20c0ae`, `0x216536`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
