# bit Generations - Digidrive

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BVHJ-r0-b1038ab5c1fc7f2a.html)**

- **Full Release Title:** bit Generations - Digidrive (Japan) (En)
- **Game Code / Family:** `BVHJ` / `BVH`
- **Release Key:** `BVHJ-r0-b1038ab5c1fc7f2a`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BVHJ-r0-b1038ab5c1fc7f2a-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `114` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `SRAM_F_V103`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x044390`, `0x045264`, `0x045290` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x044384`, `0x044448`, `0x047ecc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x051c3c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0847a0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x11265c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0847ac`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x112668`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12277a`, `0x1b8386`, `0x1b8b10`, `0x25cba0` · SDK signatures: `MBOOT` at `0x051c40`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
