# Famicom Mini 11 - Mario Bros.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FMBJ-r0-06438689da8fca36.html)**

- **Full Release Title:** Famicom Mini 11 - Mario Bros. (Japan)
- **Game Code / Family:** `FMBJ` / `FMB`
- **Release Key:** `FMBJ-r0-06438689da8fca36`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/FMBJ-r0-06438689da8fca36-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 263,840 B (257.7 KiB) (25.16%) | 19 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 784,736 B (766.3 KiB) (74.84%) | 19 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 38 |
| **Coverage %** | **25.16%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 17 / 38 (44.74%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (17 · 1,504 B (1.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000A01F8` | 392,712 B (383.5 KiB) | `8.000` bits/B | 0 |
| `0x00060040` | 262,552 B (256.4 KiB) | `8.000` bits/B | 0 |
| `0x0004D62C` | 76,096 B (74.3 KiB) | `7.999` bits/B | 0 |
| `0x000062FC` | 29,488 B (28.8 KiB) | `7.418` bits/B | 0 |
| `0x00001164` | 6,796 B (6.6 KiB) | `6.070` bits/B | 0 |

- **Download Asset Map:** [`FMBJ-r0-06438689da8fca36.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FMBJ-r0-06438689da8fca36.asset-map.json.gz) (2,733 B (2.7 KiB))

```sh
gzip -dk FMBJ-r0-06438689da8fca36.asset-map.json.gz && gbakit map verify rom.gba FMBJ-r0-06438689da8fca36.asset-map.json
gbakit assets export rom.gba --asset-map FMBJ-r0-06438689da8fca36.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `7` · RLE `0x14/15`: `21`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `51` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1023)**
- **Wireless Adapter (RFU_V1023):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1023` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00579c`, `0x005b0c`, `0x005c64` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000e30`, `0x005ab0`, `0x005d8c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0062dc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x014614`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x018a64`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0062e8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x018a70`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x000896`, `0x088b50`, `0x095c28`, `0x0a8fc8` · SDK signatures: `MBOOT` at `0x0062e0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
