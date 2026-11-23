# Winter Sports

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BWYP-r0-690214e05e7e5b77.html)** · **[Save Format Map](Winter-Sports-Save-map)**

- **Full Release Title:** Winter Sports (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BWYP` / `BWY`
- **Release Key:** `BWYP-r0-690214e05e7e5b77`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BWYP-r0-690214e05e7e5b77-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Winter Sports Save Map](Winter-Sports-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/winter-sports/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0b0dd4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
