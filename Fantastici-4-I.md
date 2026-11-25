# Fantastici 4, I

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BF4I-r0-7137f5efd4fed5b6.html)**

- **Full Release Title:** Fantastici 4, I (Italy)
- **Game Code / Family:** `BF4I` / `BF4`
- **Release Key:** `BF4I-r0-7137f5efd4fed5b6`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `9` samples (`1` looped, `288.3 KB` PCM)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`224` ASCII strings · `20` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `19` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `11` · RLE `0x14/15`: `29`
- **Scene & Packaging Footprint:** `18` ROM pointer tables (`≥32` entries, `0` `≥200`) · `269` relative `u32` TOCs · `187` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0673c0`, `0x067ce0`, `0x067cf0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x067b2c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x093d02`, `0x0b4984`, `0x0c107e`, `0x141e84`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
