# Mario vs. Donkey Kong

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BM5P-r0-771ef10cbc0a0af9.html)**

- **Full Release Title:** Mario vs. Donkey Kong (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BM5P` / `BM5`
- **Release Key:** `BM5P-r0-771ef10cbc0a0af9`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**
- **e-Reader Link:** Explicit `e-Reader` string @ `0x07817a`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x037ca8`, `0x037f4c`, `0x038018` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x037f44`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0163ac`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x01647c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x016298`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0163d4`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x016374`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x016444`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x01629c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0163d8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x808546`, `0x83c9aa`, `0x88e7fc`, `0x908c24`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
