# Pokemon - Blattgruene Edition

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPGD-r0-6ab7183caf8bf093.html)**

- **Full Release Title:** Pokemon - Blattgruene Edition (Germany)
- **Game Code / Family:** `BPGD` / `BPG`
- **Release Key:** `BPGD-r0-6ab7183caf8bf093`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 1M`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x009aa0`, `0x00a39c`, `0x00afe0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00b268`, `0x00b840`, `0x00b904`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xd249f8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x70b61c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x6f97ec`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x6f97f8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x6f9804`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU WAIT` at offset `0x43ee0a`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU BOOT` at offset `0x43ee19`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU ERROR` at offset `0x43ee28`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU RESET` at offset `0x43ee37`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CONFIG` at offset `0x43ee46`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x43ee55`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x43ee82`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SC POLL` at offset `0x43ee64`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SP POLL` at offset `0x43ee73`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SEND ERR` at offset `0x43ee91`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CP POLL` at offset `0x43eea0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e7a3a`, `0x409f38`, `0x43e48c`, `0x4a97e8` · SDK signatures: `MBOOT` at `0x6f97fc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
