# Pokemon - Edicion Verde Hoja

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPGS-r0-f8908e0bd32cf270.html)**

- **Full Release Title:** Pokemon - Edicion Verde Hoja (Spain)
- **Game Code / Family:** `BPGS` / `BPG`
- **Release Key:** `BPGS-r0-f8908e0bd32cf270`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 1M`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x009a8c`, `0x00a388`, `0x00afcc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00b254`, `0x00b82c`, `0x00b8f0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xd24a04`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x703d4c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x6f2050`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x6f205c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x6f2068`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU WAIT` at offset `0x439736`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU BOOT` at offset `0x439745`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU ERROR` at offset `0x439754`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU RESET` at offset `0x439763`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CONFIG` at offset `0x439772`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x439781`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x4397ae`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SC POLL` at offset `0x439790`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SP POLL` at offset `0x43979f`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SEND ERR` at offset `0x4397bd`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CP POLL` at offset `0x4397cc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e32d6`, `0x4048b0`, `0x438db8`, `0x472274` · SDK signatures: `MBOOT` at `0x6f2060`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
