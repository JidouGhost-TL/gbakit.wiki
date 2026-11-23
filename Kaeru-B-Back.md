# Kaeru B Back

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKDJ-r0-5aa40cdae3661d9c.html)** · **[Save Format Map](Kaeru-B-Back-Save-map)**

- **Full Release Title:** Kaeru B Back (Japan)
- **Game Code / Family:** `AKDJ` / `AKD`
- **Release Key:** `AKDJ-r0-5aa40cdae3661d9c`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AKDJ-r0-5aa40cdae3661d9c-boot.png) ![Loaded](screenshots/AKDJ-r0-5aa40cdae3661d9c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kaeru B Back Save Map](Kaeru-B-Back-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kaeru-b-back/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2136` · RLE (`0x30`): `520` · Compressed Pointer Tables: `7` · SDK Save Tags: `SRAM_F_V102`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1c95cc`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x101d54`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07a480`, `0x113096`, `0x1438e6`, `0x1d68de`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
