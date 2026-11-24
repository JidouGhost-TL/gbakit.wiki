# Metroid - Zero Mission

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMXP-r0-0d061ff36c62ebbf.html)** · **[Save Format Map](Metroid-Zero-Mission-BMXP-Save-map)**

- **Full Release Title:** Metroid - Zero Mission (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BMXP` / `BMX`
- **Release Key:** `BMXP-r0-0d061ff36c62ebbf`
- **Engine / SDK Community:** `comm-047`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BMXP-r0-0d061ff36c62ebbf-boot.png) ![Loaded](screenshots/BMXP-r0-0d061ff36c62ebbf-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Metroid - Zero Mission Save Map](Metroid-Zero-Mission-BMXP-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/metroid-zero-mission-bmxp/metroid-zero-mission-bmxp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/metroid-zero-mission-bmxp/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `15` · **Caller Chains:** `3` · **Python-Verified Checksums:** `2`

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `77` samples (`36` looped, `455.7 KB` PCM)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings · `8` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `5` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `134` ROM pointer tables (`≥32` entries, `15` `≥200`) · `0` relative `u32` TOCs · `319` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x089e20`, `0x089e7c`, `0x08a248` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x089f3c`, `0x089fa0`, `0x08a00c`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x072240`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x005206`, `0x0bfc3c`, `0x197f30`, `0x470aec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
