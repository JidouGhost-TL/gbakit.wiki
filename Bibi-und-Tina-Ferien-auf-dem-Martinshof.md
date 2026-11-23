# Bibi und Tina - Ferien auf dem Martinshof

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUXD-r1-84def3d5152667cc.html)** · **[Save Format Map](Bibi-und-Tina-Ferien-auf-dem-Martinshof-Save-map)**

- **Full Release Title:** Bibi und Tina - Ferien auf dem Martinshof (Germany) (Rev 1)
- **Game Code / Family:** `BUXD` / `BUX`
- **Release Key:** `BUXD-r1-84def3d5152667cc`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BUXD-r1-84def3d5152667cc-boot.png) ![Loaded](screenshots/BUXD-r1-84def3d5152667cc-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Bibi und Tina - Ferien auf dem Martinshof Save Map](Bibi-und-Tina-Ferien-auf-dem-Martinshof-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/bibi-und-tina-ferien-auf-dem-martinshof/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0xb99c30`, `0xb9b4b4`, `0xc34830` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0xabd0f8`, `0xac053c`, `0xac0fb0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0xb8d9d8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0xb96728`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0xbace08`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0xbeb814`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xb8e098`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xb8e2f8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0xb98960`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0xb9a1e4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
