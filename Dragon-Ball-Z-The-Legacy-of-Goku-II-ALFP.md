# Dragon Ball Z - The Legacy of Goku II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALFP-r0-a51382a23fbfba42.html)** · **[Save Format Map](Dragon-Ball-Z-The-Legacy-of-Goku-II-ALFP-Save-map)**

- **Full Release Title:** Dragon Ball Z - The Legacy of Goku II (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `ALFP` / `ALF`
- **Release Key:** `ALFP-r0-a51382a23fbfba42`
- **Engine / SDK Community:** `comm-024`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/ALFP-r0-a51382a23fbfba42-boot.png) ![Loaded](screenshots/ALFP-r0-a51382a23fbfba42-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dragon Ball Z - The Legacy of Goku II Save Map](Dragon-Ball-Z-The-Legacy-of-Goku-II-ALFP-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/dragon-ball-z-the-legacy-of-goku-ii-alfp/dragon-ball-z-the-legacy-of-goku-ii-alfp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dragon-ball-z-the-legacy-of-goku-ii-alfp/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x039490`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d661a`, `0x132eaa`, `0x160b80`, `0x27f4a2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
