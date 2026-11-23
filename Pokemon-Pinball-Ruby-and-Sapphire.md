# Pokemon Pinball - Ruby & Sapphire

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPPP-r0-cd7efd3bde3e30f1.html)**

- **Full Release Title:** Pokemon Pinball - Ruby & Sapphire (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BPPP` / `BPP`
- **Release Key:** `BPPP-r0-cd7efd3bde3e30f1`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `None / unknown`

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** 📳 Rumble Motor
- **Game Boy Player Joybus Rumble:** `gamecube_controller_rumble_via_joybus` via `0x04000134 (RCNT 0xC000 Joybus mode)`
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0013e0`, `0x001660`, `0x001958` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001438`, `0x0014b0`, `0x00151c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x7da862`, `0x8bfdd4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
