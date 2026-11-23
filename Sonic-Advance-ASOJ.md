# Sonic Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASOJ-r0-017573e07c55da4b.html)** · **[Save Format Map](Sonic-Advance-ASOJ-Save-map)**

- **Full Release Title:** Sonic Advance (Japan) (En,Ja)
- **Game Code / Family:** `ASOJ` / `ASO`
- **Release Key:** `ASOJ-r0-017573e07c55da4b`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/ASOJ-r0-017573e07c55da4b-boot.png) ![Loaded](screenshots/ASOJ-r0-017573e07c55da4b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sonic Advance Save Map](Sonic-Advance-ASOJ-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sonic-advance-asoj/sonic-advance-asoj.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-advance-asoj/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `14` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006d74`, `0x007100`, `0x007180` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00727c`, `0x0072e0`, `0x007350`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0997fe`, `0x41c636`, `0x4a6a50`, `0x57fe92`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
