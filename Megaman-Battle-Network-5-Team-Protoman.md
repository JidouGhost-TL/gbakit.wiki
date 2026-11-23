# Megaman - Battle Network 5 - Team Protoman

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRBE-r0-b35f5890f54784c9.html)**

- **Full Release Title:** Megaman - Battle Network 5 - Team Protoman (USA)
- **Game Code / Family:** `BRBE` / `BRB`
- **Release Key:** `BRBE-r0-b35f5890f54784c9`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BRBE-r0-b35f5890f54784c9-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1182` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `SRAM_V113`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x1430c8`, `0x143188`, `0x143324` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x143194`, `0x1437b0`, `0x1438a4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1bc588`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1bc594`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1bc5a0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x18531e`, `0x185d6a`, `0x1a422a`, `0x1b6c04` · SDK signatures: `MBOOT` at `0x1bc598`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
