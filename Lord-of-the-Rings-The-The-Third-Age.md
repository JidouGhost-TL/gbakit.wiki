# Lord of the Rings, The - The Third Age

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3AE-r0-721d5d0339f4c97a.html)** · **[Save Format Map](Lord-of-the-Rings-The-The-Third-Age-Save-map)**

- **Full Release Title:** Lord of the Rings, The - The Third Age (USA, Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `B3AE` / `B3A`
- **Release Key:** `B3AE-r0-721d5d0339f4c97a`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Lord of the Rings, The - The Third Age Save Map](Lord-of-the-Rings-The-The-Third-Age-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/lord-of-the-rings-the-the-third-age/lord-of-the-rings-the-the-third-age.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lord-of-the-rings-the-the-third-age/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `10` · **Caller Chains:** `0` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `56` · RLE (`0x30`): `18` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`47` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `6` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `2` `≥200`) · `92` relative `u32` TOCs · `154` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1014)**
- **Wireless Adapter (RFU_V1014):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1014` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03c73c`, `0x03c7f8`, `0x03cac0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03cc2c`, `0x03cd10`, `0x03cd8c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0xa0a3e0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0xa0a3ec`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bbb7e`, `0x0dbbec`, `0x140bb6`, `0x16df58` · SDK signatures: `MBOOT` at `0xa0a3e4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
