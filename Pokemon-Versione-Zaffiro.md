# Pokemon - Versione Zaffiro

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AXPI-r1-e2f75b0ce7c55d5c.html)**

- **Full Release Title:** Pokemon - Versione Zaffiro (Italy) (Rev 1)
- **Game Code / Family:** `AXPI` / `AXP`
- **Release Key:** `AXPI-r1-e2f75b0ce7c55d5c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AXPI-r1-e2f75b0ce7c55d5c-boot.png)

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x6b28e8`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0077c0`, `0x008034`, `0x008894` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x008f60`, `0x009024`, `0x1dea20`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x156508`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x15f950`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xd24cc0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x22891c`, `0x2375ac`, `0x47048e`, `0x4b7818`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
