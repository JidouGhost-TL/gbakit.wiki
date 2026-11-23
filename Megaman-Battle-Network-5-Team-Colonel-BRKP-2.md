# Megaman - Battle Network 5 - Team Colonel

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRKP-r0-4ade0c4ebcf2d3f2.html)**

- **Full Release Title:** Megaman - Battle Network 5 - Team Colonel (Europe) (Virtual Console)
- **Game Code / Family:** `BRKP` / `BRK`
- **Release Key:** `BRKP-r0-4ade0c4ebcf2d3f2`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x1431b0`, `0x143270`, `0x14340c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x14327c`, `0x143898`, `0x14398c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1bc670`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1bc67c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1bc688`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x185406`, `0x185e52`, `0x1a4312`, `0x1b6cec` · SDK signatures: `MBOOT` at `0x1bc680`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
