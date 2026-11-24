# Golden Sun - The Lost Age

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGFE-r0-4199d82f845edf3e.html)** · **[Save Format Map](Golden-Sun-The-Lost-Age-AGFE-Save-map)**

- **Full Release Title:** Golden Sun - The Lost Age (USA, Europe)
- **Game Code / Family:** `AGFE` / `AGF`
- **Release Key:** `AGFE-r0-4199d82f845edf3e`
- **Engine / SDK Community:** `comm-046`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AGFE-r0-4199d82f845edf3e-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Golden Sun - The Lost Age Save Map](Golden-Sun-The-Lost-Age-AGFE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/golden-sun-the-lost-age-agfe/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V123`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` ASCII strings · `8` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `0` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `32` ROM pointer tables (`≥32` entries, `5` `≥200`) · `20` relative `u32` TOCs · `67` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x016230`, `0x01633c`, `0x016368` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x016710`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x6f1968`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x791bcc`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x7eec7c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x7b7e4c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03df10`, `0x03df20`, `0x319584`, `0x319878`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
