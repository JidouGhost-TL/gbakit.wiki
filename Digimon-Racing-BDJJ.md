# Digimon Racing

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BDJJ-r0-634a839098212d85.html)**

- **Full Release Title:** Digimon Racing (Japan)
- **Game Code / Family:** `BDJJ` / `BDJ`
- **Release Key:** `BDJJ-r0-634a839098212d85`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BDJJ-r0-634a839098212d85-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `401` · RLE (`0x30`): `389` · Compressed Pointer Tables: `8` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,588,092 B (2.47 MiB) (30.85%) | 1,820 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 125,887 B (122.9 KiB) (1.50%) | 1 |
| **Unknown** | 5,674,629 B (5.41 MiB) (67.65%) | 1,783 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,604 |
| **Coverage %** | **32.35%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,977 / 3,604 (54.86%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (407 · 2,387,309 B (2.28 MiB)) · `gfx.gba-palette` (1,359 · 89,088 B (87.0 KiB)) · `compress.bios-rle` (7 · 62,411 B (60.9 KiB)) · `compress.bios-lz77` (46 · 49,092 B (47.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00110494` | 672,560 B (656.8 KiB) | `6.106` bits/B | 1 |
| `0x00222E70` | 349,576 B (341.4 KiB) | `6.159` bits/B | 0 |
| `0x00278418` | 274,380 B (267.9 KiB) | `6.059` bits/B | 0 |
| `0x00202AD4` | 131,964 B (128.9 KiB) | `6.127` bits/B | 0 |
| `0x001E283D` | 122,883 B (120.0 KiB) | `6.206` bits/B | 0 |

- **Download Asset Map:** [`BDJJ-r0-634a839098212d85.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BDJJ-r0-634a839098212d85.asset-map.json.gz) (215,275 B (210.2 KiB))

```sh
gzip -dk BDJJ-r0-634a839098212d85.asset-map.json.gz && gbakit map verify rom.gba BDJJ-r0-634a839098212d85.asset-map.json
gbakit assets export rom.gba --asset-map BDJJ-r0-634a839098212d85.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`27` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `82` · Huffman `0x13`: `67` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `3` `≥200`) · `15` relative `u32` TOCs · `175` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1014)**
- **Wireless Adapter (RFU_V1014):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1014` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x011da0`, `0x011f4c`, `0x012008` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x012434`, `0x012518`, `0x012594`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x008204`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x008640`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x008208`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0086b0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0082ac`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0082dc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x00820c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x008258`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x7c3138`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x7c3144`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d2862`, `0x0ddd8e`, `0x2bc616`, `0x2d5b3c` · SDK signatures: `MBOOT` at `0x7c313c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
