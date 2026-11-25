# Sonic Advance 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3SJ-r0-40bfd796cbaa166b.html)**

- **Full Release Title:** Sonic Advance 3 (Japan) (En,Ja,Fr,De,Es,It) (Virtual Console)
- **Game Code / Family:** `B3SJ` / `B3S`
- **Release Key:** `B3SJ-r0-40bfd796cbaa166b`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`72` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `7` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `39` ROM pointer tables (`≥32` entries, `6` `≥200`) · `10` relative `u32` TOCs · `362` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x0c63ec` · official 18 KB GBP logo @ `0x2ac188`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x023aa4`, `0x023bd8`, `0x023c88` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x08d394`, `0x0c39b0`, `0x0c3a14`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c752a`, `0x0cf340`, `0x0edf64`, `0x12b712`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
