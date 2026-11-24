# Boulder Dash EX

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ABDP-r0-7b1547e7c3c111eb.html)** · **[Save Format Map](Boulder-Dash-EX-ABDP-Save-map)**

- **Full Release Title:** Boulder Dash EX (Europe) (En,Fr,De)
- **Game Code / Family:** `ABDP` / `ABD`
- **Release Key:** `ABDP-r0-7b1547e7c3c111eb`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ABDP-r0-7b1547e7c3c111eb-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Boulder Dash EX Save Map](Boulder-Dash-EX-ABDP-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/boulder-dash-ex-abdp/boulder-dash-ex-abdp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/boulder-dash-ex-abdp/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `11` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x05b058`, `0x05b644`, `0x05df30` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x05e48c`, `0x05e5f4`, `0x05e658`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05ef16`, `0x1f35e6`, `0x201786`, `0x235cdc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
