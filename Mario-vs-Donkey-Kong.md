# Mario vs. Donkey Kong

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BM5E-r0-688fa9c01be4cbfe.html)** · **[Save Format Map](Mario-vs-Donkey-Kong-Save-map)**

- **Full Release Title:** Mario vs. Donkey Kong (USA, Australia)
- **Game Code / Family:** `BM5E` / `BM5`
- **Release Key:** `BM5E-r0-688fa9c01be4cbfe`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mario vs. Donkey Kong Save Map](Mario-vs-Donkey-Kong-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mario-vs-donkey-kong/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**
- **e-Reader Link:** Explicit `e-Reader` string @ `0x076686`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x037c74`, `0x037f18`, `0x037fe4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x037f10`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x014f38`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x015008`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x014e24`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x014f60`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x014f00`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x014fd0`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x014e28`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x014f64`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x7b9a90`, `0x80e3e6`, `0x83e6aa`, `0x84eaa0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
