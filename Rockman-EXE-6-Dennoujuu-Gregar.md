# Rockman EXE 6 - Dennoujuu Gregar

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BR5J-r0-9b31d762be54ab6f.html)**

- **Full Release Title:** Rockman EXE 6 - Dennoujuu Gregar (Japan) (Virtual Console)
- **Game Code / Family:** `BR5J` / `BR5`
- **Release Key:** `BR5J-r0-9b31d762be54ab6f`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x150b50`, `0x150c10`, `0x150dac` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x150c1c`, `0x151238`, `0x15132c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1ccde0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1d52c8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1ccdec`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1d52d4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1ccdf8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1d52e0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ade9c`, `0x0ddf18`, `0x1663ee`, `0x166e3a` · SDK signatures: `MBOOT` at `0x1ccdf0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
