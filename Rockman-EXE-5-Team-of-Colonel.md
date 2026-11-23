# Rockman EXE 5 - Team of Colonel

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRKJ-r0-f87917db65c9ef35.html)**

- **Full Release Title:** Rockman EXE 5 - Team of Colonel (Japan) (Virtual Console)
- **Game Code / Family:** `BRKJ` / `BRK`
- **Release Key:** `BRKJ-r0-f87917db65c9ef35`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x142d30`, `0x142df0`, `0x142f7c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x142dfc`, `0x143408`, `0x1434fc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1bc1d8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1bc1e4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1bc1f0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06dcfa`, `0x06ddda`, `0x06de4e`, `0x06dec2` · SDK signatures: `MBOOT` at `0x1bc1e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
