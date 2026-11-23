# Drill Dozer

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/V49E-r0-95b8a2b69103dcbc.html)**

- **Full Release Title:** Drill Dozer (USA)
- **Game Code / Family:** `V49E` / `V49`
- **Release Key:** `V49E-r0-95b8a2b69103dcbc`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/V49E-r0-95b8a2b69103dcbc-boot.png)

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** 📳 Rumble Motor
- **Cartridge Rumble Motor:** `built_in_vibration_motor` actuated by `bit_3 (0x08 on GPIO_PORT_DATA)`
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0c2d54`, `0x0c3008` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0c2dd8`, `0x0c2e5c`, `0x0c2ec8`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x02be0c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1103ae`, `0x200332`, `0x510884`, `0x540832`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
