# Vattroller X - Taikenban

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRXJ-r0-236d9d15f038de29.html)**

- **Full Release Title:** Vattroller X - Taikenban (Japan) (Demo) (Kiosk, GameCube)
- **Game Code / Family:** `BRXJ` / `BRX`
- **Release Key:** `BRXJ-r0-236d9d15f038de29`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BRXJ-r0-236d9d15f038de29-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V103`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x02190c`, `0x0227e0`, `0x02280c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x021900`, `0x0219c4`, `0x025448`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0e4d00`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0e4d0c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x097f86`, `0x09fb7a`, `0x0a181e`, `0x421a7e` · SDK signatures: `MBOOT` at `0x0e4d04`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
