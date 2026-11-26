# Famicom Mini 18 - Makaimura

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FMKJ-r0-4a20563455d7eff5.html)** · **[Save Format Map](Famicom-Mini-18-Makaimura-Save-map)**

- **Full Release Title:** Famicom Mini 18 - Makaimura (Japan)
- **Game Code / Family:** `FMKJ` / `FMK`
- **Release Key:** `FMKJ-r0-4a20563455d7eff5`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FMKJ-r0-4a20563455d7eff5-boot.png) ![Loaded](screenshots/FMKJ-r0-4a20563455d7eff5-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 18 - Makaimura Save Map](Famicom-Mini-18-Makaimura-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-18-makaimura/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 264,224 B (258.0 KiB) (25.20%) | 16 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 784,352 B (766.0 KiB) (74.80%) | 16 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 32 |
| **Coverage %** | **25.20%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 14 / 32 (43.75%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (14 · 1,888 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00060680` | 653,696 B (638.4 KiB) | `8.000` bits/B | 0 |
| `0x0004D854` | 75,544 B (73.8 KiB) | `7.999` bits/B | 0 |
| `0x000051E4` | 34,416 B (33.6 KiB) | `7.341` bits/B | 0 |
| `0x000011BC` | 6,800 B (6.6 KiB) | `6.066` bits/B | 0 |
| `0x000000C0` | 4,168 B (4.1 KiB) | `6.389` bits/B | 0 |

- **Download Asset Map:** [`FMKJ-r0-4a20563455d7eff5.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FMKJ-r0-4a20563455d7eff5.asset-map.json.gz) (2,359 B (2.3 KiB))

```sh
gzip -dk FMKJ-r0-4a20563455d7eff5.asset-map.json.gz && gbakit map verify rom.gba FMKJ-r0-4a20563455d7eff5.asset-map.json
gbakit assets export rom.gba --asset-map FMKJ-r0-4a20563455d7eff5.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `9` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `54` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1023)**
- **Wireless Adapter (RFU_V1023):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1023` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0057cc`, `0x005b38`, `0x005c8c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000e8c`, `0x005adc`, `0x005db4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x006304`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x014a30`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x018ea8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x006310`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x018eb4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0008f2`, `0x01adae`, `0x058bca`, `0x05f9f8` · SDK signatures: `MBOOT` at `0x006308`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
