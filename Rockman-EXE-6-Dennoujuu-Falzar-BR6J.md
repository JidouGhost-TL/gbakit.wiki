# Rockman EXE 6 - Dennoujuu Falzar

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BR6J-r0-79f89a909f645b34.html)**

- **Full Release Title:** Rockman EXE 6 - Dennoujuu Falzar (Japan) (Virtual Console)
- **Game Code / Family:** `BR6J` / `BR6`
- **Release Key:** `BR6J-r0-79f89a909f645b34`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x14f014`, `0x14f0d4`, `0x14f270` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x14f0e0`, `0x14f6fc`, `0x14f7f0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1cb2a4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1d52c8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1cb2b0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1d52d4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1cb2bc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1d52e0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1648b2`, `0x1652fe`, `0x181b22`, `0x5111fc` · SDK signatures: `MBOOT` at `0x1cb2b4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
