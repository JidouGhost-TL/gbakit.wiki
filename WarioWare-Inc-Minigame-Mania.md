# WarioWare, Inc. - Minigame Mania

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZWP-r0-c298d2b040ad4f2c.html)** · **[Save Format Map](WarioWare-Inc-Minigame-Mania-Save-map)**

- **Full Release Title:** WarioWare, Inc. - Minigame Mania (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AZWP` / `AZW`
- **Release Key:** `AZWP-r0-c298d2b040ad4f2c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AZWP-r0-c298d2b040ad4f2c-boot.png) ![Loaded](screenshots/AZWP-r0-c298d2b040ad4f2c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[WarioWare, Inc. - Minigame Mania Save Map](WarioWare-Inc-Minigame-Mania-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/warioware-inc-minigame-mania/warioware-inc-minigame-mania.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/warioware-inc-minigame-mania/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `19` · **Caller Chains:** `6` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x15f43e`, `0x182ab8`, `0x1c7e2e`, `0x1d8c6a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
