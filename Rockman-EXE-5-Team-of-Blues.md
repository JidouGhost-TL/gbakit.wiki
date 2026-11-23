# Rockman EXE 5 - Team of Blues

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRBJ-r0-8cea3b512770660d.html)**

- **Full Release Title:** Rockman EXE 5 - Team of Blues (Japan) (Virtual Console)
- **Game Code / Family:** `BRBJ` / `BRB`
- **Release Key:** `BRBJ-r0-8cea3b512770660d`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x142c48`, `0x142d08`, `0x142e94` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x142d14`, `0x143320`, `0x143414`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1bc0f0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1bc0fc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1bc108`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ade20`, `0x0cde34`, `0x184e86`, `0x1858d2` · SDK signatures: `MBOOT` at `0x1bc100`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
