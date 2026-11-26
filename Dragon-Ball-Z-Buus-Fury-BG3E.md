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

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 203,576 B (198.8 KiB) (2.43%) | 2,425 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 292,440 B (285.6 KiB) (3.49%) | 1 |
| **Unknown** | 7,892,592 B (7.53 MiB) (94.09%) | 2,316 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,742 |
| **Coverage %** | **5.91%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,468 / 4,742 (52.05%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,423 · 178,816 B (174.6 KiB)) · `compress.bios-huffman` (1 · 24,568 B (24.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00092CAC` | 545,780 B (533.0 KiB) | `7.836` bits/B | 0 |
| `0x00748C48` | 458,080 B (447.3 KiB) | `6.223` bits/B | 0 |
| `0x001180C0` | 412,080 B (402.4 KiB) | `7.836` bits/B | 0 |
| `0x006B82FC` | 262,128 B (256.0 KiB) | `7.706` bits/B | 0 |
| `0x00342A04` | 195,776 B (191.2 KiB) | `7.398` bits/B | 0 |

- **Download Asset Map:** [`BG3E-r0-940ad5f01db4465b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BG3E-r0-940ad5f01db4465b.asset-map.json.gz) (290,058 B (283.3 KiB))

```sh
gzip -dk BG3E-r0-940ad5f01db4465b.asset-map.json.gz && gbakit map verify rom.gba BG3E-r0-940ad5f01db4465b.asset-map.json
gbakit assets export rom.gba --asset-map BG3E-r0-940ad5f01db4465b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `31` · Huffman `0x13`: `10` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `78` ROM pointer tables (`≥32` entries, `5` `≥200`) · `5` relative `u32` TOCs · `139` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU-MBOOT)**
- **Wireless Adapter (RFU-MBOOT):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x040ea4`, `0x38f1f8`, `0x38f570` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03d4cc`, `0x040e8c`, `0x040f84`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x7b7734`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b29ba`, `0x0fdd66`, `0x1215a0`, `0x1515a2` · SDK signatures: `MBOOT` at `0x7b7738`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
