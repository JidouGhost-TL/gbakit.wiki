# Digimon - Battle Spirit 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BDSP-r0-6362b9ea3f4c9955.html)** · **[Save Format Map](Digimon-Battle-Spirit-2-Save-map)**

- **Full Release Title:** Digimon - Battle Spirit 2 (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BDSP` / `BDS`
- **Release Key:** `BDSP-r0-6362b9ea3f4c9955`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BDSP-r0-6362b9ea3f4c9955-boot.png) ![Loaded](screenshots/BDSP-r0-6362b9ea3f4c9955-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Digimon - Battle Spirit 2 Save Map](Digimon-Battle-Spirit-2-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/digimon-battle-spirit-2/digimon-battle-spirit-2.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/digimon-battle-spirit-2/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `6` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x367b34`, `0x367b68` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x15b760`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x019158`, `0x06117a`, `0x20a806`, `0x375a54`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
