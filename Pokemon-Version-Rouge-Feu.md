# Pokemon - Version Rouge Feu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPRF-r0-245866842349cedb.html)**

- **Full Release Title:** Pokemon - Version Rouge Feu (France)
- **Game Code / Family:** `BPRF` / `BPR`
- **Release Key:** `BPRF-r0-245866842349cedb`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 1M`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x009a8c`, `0x00a388`, `0x00afcc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00b254`, `0x00b82c`, `0x00b8f0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xd24a04`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x703e28`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x6f2124`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x6f2130`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x6f213c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU WAIT` at offset `0x437166`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU BOOT` at offset `0x437175`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU ERROR` at offset `0x437184`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU RESET` at offset `0x437193`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CONFIG` at offset `0x4371a2`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x4371b1`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x4371de`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SC POLL` at offset `0x4371c0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SP POLL` at offset `0x4371cf`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SEND ERR` at offset `0x4371ed`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CP POLL` at offset `0x4371fc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e1f9a`, `0x402b00`, `0x4367e8`, `0x4a2120` · SDK signatures: `MBOOT` at `0x6f2134`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
