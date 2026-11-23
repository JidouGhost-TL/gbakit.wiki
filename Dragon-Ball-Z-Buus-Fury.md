# Dragon Ball Z - Buu's Fury

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BG3E-r0-940ad5f01db4465b.html)**

- **Full Release Title:** Dragon Ball Z - Buu's Fury (USA)
- **Game Code / Family:** `BG3E` / `BG3`
- **Release Key:** `BG3E-r0-940ad5f01db4465b`
- **Engine / SDK Community:** `comm-024`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BG3E-r0-940ad5f01db4465b-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x040ea4`, `0x38f1f8`, `0x38f570` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03d4cc`, `0x040e8c`, `0x040f84`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x7b7734`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b29ba`, `0x0fdd66`, `0x1215a0`, `0x1515a2` · SDK signatures: `MBOOT` at `0x7b7738`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
