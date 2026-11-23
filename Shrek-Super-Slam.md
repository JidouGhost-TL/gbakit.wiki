# Shrek - Super Slam

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4UP-r0-3cae12daf38035a6.html)**

- **Full Release Title:** Shrek - Super Slam (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `B4UP` / `B4U`
- **Release Key:** `B4UP-r0-3cae12daf38035a6`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `None / unknown`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03002c`, `0x0300e8`, `0x030450` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03050c`, `0x0305f0`, `0x03066c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x7e0780`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x7e078c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3ebf28`, `0x469042`, `0x49495e`, `0x4e5a72` · SDK signatures: `MBOOT` at `0x7e0784`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
