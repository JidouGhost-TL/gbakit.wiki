# Legend of Zelda, The - A Link to the Past & Four Swords

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZLP-r0-12fbb8aaafe63b08.html)** · **[Save Format Map](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-AZLP-Save-map)**

- **Full Release Title:** Legend of Zelda, The - A Link to the Past & Four Swords (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AZLP` / `AZL`
- **Release Key:** `AZLP-r0-12fbb8aaafe63b08`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AZLP-r0-12fbb8aaafe63b08-boot.png) ![Loaded](screenshots/AZLP-r0-12fbb8aaafe63b08-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Legend of Zelda, The - A Link to the Past & Four Swords Save Map](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-AZLP-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/legend-of-zelda-the-a-link-to-the-past-and-four-swords-azlp/legend-of-zelda-the-a-link-to-the-past-and-four-swords-azlp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/legend-of-zelda-the-a-link-to-the-past-and-four-swords-azlp/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `16` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00c7a0`, `0x00c81c`, `0x00c848` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00cba8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1a3ea8`, `0x1c41d4`, `0x27daba`, `0x2d8a8c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
