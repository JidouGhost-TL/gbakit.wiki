# Lord of the Rings, The - Ou no Kikan

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BLRJ-r0-f250158fe77e6a26.html)** · **[Save Format Map](Lord-of-the-Rings-The-Ou-no-Kikan-Save-map)**

- **Full Release Title:** Lord of the Rings, The - Ou no Kikan (Japan)
- **Game Code / Family:** `BLRJ` / `BLR`
- **Release Key:** `BLRJ-r0-f250158fe77e6a26`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BLRJ-r0-f250158fe77e6a26-boot.png) ![Loaded](screenshots/BLRJ-r0-f250158fe77e6a26-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Lord of the Rings, The - Ou no Kikan Save Map](Lord-of-the-Rings-The-Ou-no-Kikan-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lord-of-the-rings-the-ou-no-kikan/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x046488`, `0x046544`, `0x04661c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x046998`, `0x046a74`, `0x046af0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x021210`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x070f3c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x021214`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0216f0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0212d4`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x021304`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x021218`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x021264`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2eab2e`, `0x39ee3e`, `0x44733a`, `0x49590e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
