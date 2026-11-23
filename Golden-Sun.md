# Golden Sun

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGSE-r0-c14f1151897e8d73.html)** · **[Save Format Map](Golden-Sun-Save-map)**

- **Full Release Title:** Golden Sun (USA, Europe)
- **Game Code / Family:** `AGSE` / `AGS`
- **Release Key:** `AGSE-r0-c14f1151897e8d73`
- **Engine / SDK Community:** `comm-046`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AGSE-r0-c14f1151897e8d73-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Golden Sun Save Map](Golden-Sun-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/golden-sun/golden-sun.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/golden-sun/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `0` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V123`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005dbc`, `0x005ed0`, `0x005f00` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0062b4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x35b660`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0710e2`, `0x18d9b2`, `0x18dca6`, `0x190d1e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
