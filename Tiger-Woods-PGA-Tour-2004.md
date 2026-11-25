# Tiger Woods PGA Tour 2004

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTWE-r0-1fd3e381d002f0c2.html)** · **[Save Format Map](Tiger-Woods-PGA-Tour-2004-Save-map)**

- **Full Release Title:** Tiger Woods PGA Tour 2004 (USA, Europe)
- **Game Code / Family:** `BTWE` / `BTW`
- **Release Key:** `BTWE-r0-1fd3e381d002f0c2`
- **Engine / SDK Community:** `comm-029`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BTWE-r0-1fd3e381d002f0c2-boot.png) ![Loaded](screenshots/BTWE-r0-1fd3e381d002f0c2-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tiger Woods PGA Tour 2004 Save Map](Tiger-Woods-PGA-Tour-2004-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tiger-woods-pga-tour-2004/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `3010` · RLE (`0x30`): `871` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`259` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `30` · Huffman `0x13`: `4` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `69` ROM pointer tables (`≥32` entries, `4` `≥200`) · `1` relative `u32` TOCs · `119` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003194`, `0x0031e4`, `0x00354c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x004fc0`, `0x005120`, `0x1857ec`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x025218`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x02528c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x025178`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x025220`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x025054`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x025158`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x025050`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x025180`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2209c4`, `0x42146c`, `0x488f7a`, `0x48ba04` · ARM SWI 0x25 (`0xEF000025`): `0x1e8714`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
