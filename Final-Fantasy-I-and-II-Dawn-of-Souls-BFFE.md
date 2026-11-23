# Final Fantasy I & II - Dawn of Souls

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFFE-r0-bbafb77d2be577ca.html)** · **[Save Format Map](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE-Save-map)**

- **Full Release Title:** Final Fantasy I & II - Dawn of Souls (USA)
- **Game Code / Family:** `BFFE` / `BFF`
- **Release Key:** `BFFE-r0-bbafb77d2be577ca`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Final Fantasy I & II - Dawn of Souls Save Map](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-i-and-ii-dawn-of-souls-bffe/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x72b4a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x34ba9a`, `0x43b996`, `0x43cade`, `0x495712`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
