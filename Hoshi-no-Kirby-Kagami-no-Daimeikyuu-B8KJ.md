# Hoshi no Kirby - Kagami no Daimeikyuu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B8KJ-r1-04d081f3a97a1bfc.html)**

- **Full Release Title:** Hoshi no Kirby - Kagami no Daimeikyuu (Japan) (Rev 1) (Virtual Console)
- **Game Code / Family:** `B8KJ` / `B8K`
- **Release Key:** `B8KJ-r1-04d081f3a97a1bfc`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/B8KJ-r1-04d081f3a97a1bfc-boot.png) ![Loaded](screenshots/B8KJ-r1-04d081f3a97a1bfc-loaded.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`9` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `5` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `46` ROM pointer tables (`≥32` entries, `16` `≥200`) · `6` relative `u32` TOCs · `291` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x158b84`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01fa5c`, `0x0302a8`, `0x030328` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x030964`, `0x031674`, `0x1577f0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x125b50`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x125d48`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1592ce`, `0x16bb5a`, `0x25f826`, `0x27f858`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
