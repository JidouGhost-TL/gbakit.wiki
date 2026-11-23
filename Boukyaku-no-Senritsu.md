# Boukyaku no Senritsu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BBSJ-r0-de82f7cfd0a3218a.html)** · **[Save Format Map](Boukyaku-no-Senritsu-Save-map)**

- **Full Release Title:** Boukyaku no Senritsu (Japan)
- **Game Code / Family:** `BBSJ` / `BBS`
- **Release Key:** `BBSJ-r0-de82f7cfd0a3218a`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BBSJ-r0-de82f7cfd0a3218a-boot.png) ![Loaded](screenshots/BBSJ-r0-de82f7cfd0a3218a-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Boukyaku no Senritsu Save Map](Boukyaku-no-Senritsu-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/boukyaku-no-senritsu/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x114348`, `0x11555e`, `0x132a8a`, `0x13a15a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
