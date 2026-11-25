# Mario & Luigi - Superstar Saga

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A88P-r0-017565a819014087.html)**

- **Full Release Title:** Mario & Luigi - Superstar Saga (Europe) (En,Fr,De,Es,It) (Virtual Console)
- **Game Code / Family:** `A88P` / `A88`
- **Release Key:** `A88P-r0-017565a819014087`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/A88P-r0-017565a819014087-boot.png) ![Loaded](screenshots/A88P-r0-017565a819014087-loaded.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`21,988` ASCII strings · `7` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `66` ROM pointer tables (`≥32` entries, `25` `≥200`) · `84` relative `u32` TOCs · `241` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x1e263c` · `0x1e27bc`

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x01a848` · official 18 KB GBP logo @ `0x1de8c4`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x019e34`, `0x019f1c`, `0x019f6c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01a7a0`, `0x01a814`, `0x01a888`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x124c74`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x12510c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x34c7cc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x66e4a4`, `0xf6f326`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
