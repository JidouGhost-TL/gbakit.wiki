# Drill Dozer

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/V49P-r0-e6cc0b5212ab52d5.html)**

- **Full Release Title:** Drill Dozer (Europe) (En,Fr,De,Es,It) (Virtual Console)
- **Game Code / Family:** `V49P` / `V49`
- **Release Key:** `V49P-r0-e6cc0b5212ab52d5`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** 📳 Rumble Motor
- **Cartridge Rumble Motor:** `built_in_vibration_motor` actuated by `bit_3 (0x08 on GPIO_PORT_DATA)`
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0c3f24`, `0x0c41d8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0c3fa8`, `0x0c402c`, `0x0c4098`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x02d13c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1119c2`, `0x201946`, `0x590f2a`, `0x5ad338`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
