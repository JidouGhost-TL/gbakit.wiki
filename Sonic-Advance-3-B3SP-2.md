# Sonic Advance 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3SP-r0-ed60aec9fe8a8b56.html)**

- **Full Release Title:** Sonic Advance 3 (Europe) (En,Ja,Fr,De,Es,It) (Beta)
- **Game Code / Family:** `B3SP` / `B3S`
- **Release Key:** `B3SP-r0-ed60aec9fe8a8b56`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`72` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `7` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `39` ROM pointer tables (`≥32` entries, `6` `≥200`) · `10` relative `u32` TOCs · `362` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x0bfa90` · official 18 KB GBP logo @ `0x2aec64`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x020810`, `0x0208fc`, `0x0209ac` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x085438`, `0x0bd054`, `0x0bd0b8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c0bce`, `0x0e76e4`, `0x124e92`, `0x13ac64`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
