# Pokemon - Edicion Rubi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AXVS-r1-0db39958c19abced.html)**

- **Full Release Title:** Pokemon - Edicion Rubi (Spain) (Rev 1)
- **Game Code / Family:** `AXVS` / `AXV`
- **Release Key:** `AXVS-r1-0db39958c19abced`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x6b5d58`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0077c0`, `0x008034`, `0x008894` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x008f60`, `0x009024`, `0x1e1b14`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x156650`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x15fa98`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xd24c88`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x14b93c`, `0x22ba34`, `0x23a6c4`, `0x4738fe`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
