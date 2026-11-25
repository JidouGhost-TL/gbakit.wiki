# Konjiki no Gashbell!! Yuujou no Zakeru - Dream Tag Tournament

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUDJ-r0-0162c1e8ad130d2a.html)**

- **Full Release Title:** Konjiki no Gashbell!! Yuujou no Zakeru - Dream Tag Tournament (Japan)
- **Game Code / Family:** `BUDJ` / `BUD`
- **Release Key:** `BUDJ-r0-0162c1e8ad130d2a`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BUDJ-r0-0162c1e8ad130d2a-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `548` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`5` ASCII strings · `200` Shift-JIS runs · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `42` · LZ77 `0x11/12`: `44` · Huffman `0x13`: `27` · RLE `0x14/15`: `25`
- **Scene & Packaging Footprint:** `80` ROM pointer tables (`≥32` entries, `2` `≥200`) · `6` relative `u32` TOCs · `232` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x084f50` · official 18 KB GBP logo @ `0xfa54a8`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000988`, `0x000b24`, `0x000e08` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000eb8`, `0x084230`, `0x08434c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1cc518`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a27b6`, `0x0a99c2`, `0x0b4882`, `0x15f9e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
