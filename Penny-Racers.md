# Penny Racers

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AQAP-r0-82bac8cd9baff990.html)** · **[Save Format Map](Penny-Racers-Save-map)**

- **Full Release Title:** Penny Racers (Europe)
- **Game Code / Family:** `AQAP` / `AQA`
- **Release Key:** `AQAP-r0-82bac8cd9baff990`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AQAP-r0-82bac8cd9baff990-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Penny Racers Save Map](Penny-Racers-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/penny-racers/penny-racers.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/penny-racers/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `15` · **Caller Chains:** `5` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000e58`, `0x000ea8`, `0x000f08` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x004480`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x049c36`, `0x075922`, `0x0cfb88`, `0x127060`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
