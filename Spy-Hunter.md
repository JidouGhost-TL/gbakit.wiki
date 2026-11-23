# Spy Hunter

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHNE-r0-cf32ee296ac04fd6.html)** · **[Save Format Map](Spy-Hunter-Save-map)**

- **Full Release Title:** Spy Hunter (USA) (En,Ja,Fr,De,Es)
- **Game Code / Family:** `AHNE` / `AHN`
- **Release Key:** `AHNE-r0-cf32ee296ac04fd6`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Spy Hunter Save Map](Spy-Hunter-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spy-hunter/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0278d8`, `0x02798c`, `0x0279e0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0276b4`, `0x027a78`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x50f318`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x53b862`, `0x53e064`, `0x564b10`, `0x58ade4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
