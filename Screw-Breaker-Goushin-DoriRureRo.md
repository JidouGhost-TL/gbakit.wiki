# Screw Breaker - Goushin DoriRureRo

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/V49J-r0-411cc8ffdacd5698.html)**

- **Full Release Title:** Screw Breaker - Goushin DoriRureRo (Japan)
- **Game Code / Family:** `V49J` / `V49`
- **Release Key:** `V49J-r0-411cc8ffdacd5698`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/V49J-r0-411cc8ffdacd5698-boot.png)

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** 📳 Rumble Motor
- **Cartridge Rumble Motor:** `built_in_vibration_motor` actuated by `bit_3 (0x08 on GPIO_PORT_DATA)`
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0c2fd8`, `0x0c328c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0c305c`, `0x0c30e0`, `0x0c314c`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x02be00`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11036a`, `0x200316`, `0x5097b8`, `0x539766`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
