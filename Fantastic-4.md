# Fantastic 4

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BF4E-r0-25fc394e58eb4ae1.html)**

- **Full Release Title:** Fantastic 4 (USA)
- **Game Code / Family:** `BF4E` / `BF4`
- **Release Key:** `BF4E-r0-25fc394e58eb4ae1`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `None / unknown`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `2` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`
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
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x067120`, `0x067a40`, `0x067a50` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x06788c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x093a62`, `0x0b46e4`, `0x0c0dde`, `0x141be4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
