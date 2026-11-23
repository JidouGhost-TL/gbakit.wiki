# Dokodemo Taikyoku - Yakuman Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AYAJ-r1-ff26cf656403a558.html)** · **[Save Format Map](Dokodemo-Taikyoku-Yakuman-Advance-Save-map)**

- **Full Release Title:** Dokodemo Taikyoku - Yakuman Advance (Japan) (Rev 1)
- **Game Code / Family:** `AYAJ` / `AYA`
- **Release Key:** `AYAJ-r1-ff26cf656403a558`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AYAJ-r1-ff26cf656403a558-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dokodemo Taikyoku - Yakuman Advance Save Map](Dokodemo-Taikyoku-Yakuman-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dokodemo-taikyoku-yakuman-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000650`, `0x000738`, `0x000980` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0008f4`, `0x045764`, `0x045984`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05f5d6`, `0x0d4526`, `0x302d20`, `0x31e106`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
