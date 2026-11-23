# Fire Emblem - The Sacred Stones

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BE8E-r0-638cda9d9b726572.html)** · **[Save Format Map](Fire-Emblem-The-Sacred-Stones-Save-map)**

- **Full Release Title:** Fire Emblem - The Sacred Stones (USA, Australia)
- **Game Code / Family:** `BE8E` / `BE8`
- **Release Key:** `BE8E-r0-638cda9d9b726572`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BE8E-r0-638cda9d9b726572-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Fire Emblem - The Sacred Stones Save Map](Fire-Emblem-The-Sacred-Stones-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/fire-emblem-the-sacred-stones/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `21` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x041620`, `0x04166c`, `0x0416a4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x041a84`, `0x04db10`, `0x04db74`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x6438f8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d169a`, `0x1f5a3e`, `0x1fcd82`, `0x27f826`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
