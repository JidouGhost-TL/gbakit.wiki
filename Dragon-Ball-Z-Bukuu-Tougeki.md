# Dragon Ball Z - Bukuu Tougeki

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZJJ-r0-1aa47934a937cdf1.html)** · **[Save Format Map](Dragon-Ball-Z-Bukuu-Tougeki-Save-map)**

- **Full Release Title:** Dragon Ball Z - Bukuu Tougeki (Japan)
- **Game Code / Family:** `AZJJ` / `AZJ`
- **Release Key:** `AZJJ-r0-1aa47934a937cdf1`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AZJJ-r0-1aa47934a937cdf1-boot.png) ![Loaded](screenshots/AZJJ-r0-1aa47934a937cdf1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dragon Ball Z - Bukuu Tougeki Save Map](Dragon-Ball-Z-Bukuu-Tougeki-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/dragon-ball-z-bukuu-tougeki/dragon-ball-z-bukuu-tougeki.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dragon-ball-z-bukuu-tougeki/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `16` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00196c`, `0x0019ec`, `0x001a18` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001d68`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b2b52`, `0x0bae8e`, `0x0bead0`, `0x0cdd86`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
