# Fire Pro Wrestling

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFPE-r0-58afd5ced5c16adf.html)** · **[Save Format Map](Fire-Pro-Wrestling-Save-map)**

- **Full Release Title:** Fire Pro Wrestling (USA, Europe)
- **Game Code / Family:** `AFPE` / `AFP`
- **Release Key:** `AFPE-r0-58afd5ced5c16adf`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AFPE-r0-58afd5ced5c16adf-boot.png) ![Loaded](screenshots/AFPE-r0-58afd5ced5c16adf-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Fire Pro Wrestling Save Map](Fire-Pro-Wrestling-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/fire-pro-wrestling/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `713` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V123`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x029b30`, `0x029c10`, `0x040168` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x044ec4`, `0x045e64`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ed382`, `0x18de86`, `0x1daa20`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
