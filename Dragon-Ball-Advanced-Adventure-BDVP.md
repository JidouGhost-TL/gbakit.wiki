# Dragon Ball - Advanced Adventure

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BDVP-r0-015ab2129d6f4315.html)**

- **Full Release Title:** Dragon Ball - Advanced Adventure (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BDVP` / `BDV`
- **Release Key:** `BDVP-r0-015ab2129d6f4315`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BDVP-r0-015ab2129d6f4315-boot.png) ![Loaded](screenshots/BDVP-r0-015ab2129d6f4315-loaded.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`23` ASCII strings · `44` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `143` ROM pointer tables (`≥32` entries, `5` `≥200`) · `11` relative `u32` TOCs · `464` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x115b48` · official 18 KB GBP logo @ `0xe6ef48`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0004c4`, `0x000660`, `0x000974` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000a24`, `0x0f3d50`, `0x114e28`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x866236`, `0x876004`, `0xabfa54`, `0xb404f4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
