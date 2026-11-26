# Famicom Mini 08 - Mappy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FMPJ-r0-ec1bd6efabfb1689.html)** · **[Save Format Map](Famicom-Mini-08-Mappy-Save-map)**

- **Full Release Title:** Famicom Mini 08 - Mappy (Japan) (En)
- **Game Code / Family:** `FMPJ` / `FMP`
- **Release Key:** `FMPJ-r0-ec1bd6efabfb1689`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FMPJ-r0-ec1bd6efabfb1689-boot.png) ![Loaded](screenshots/FMPJ-r0-ec1bd6efabfb1689-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 08 - Mappy Save Map](Famicom-Mini-08-Mappy-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-08-mappy/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,600 B (1.6 KiB) (0.15%) | 15 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 898,060 B (877.0 KiB) (85.65%) | 1 |
| **Unknown** | 148,916 B (145.4 KiB) (14.20%) | 15 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 31 |
| **Coverage %** | **85.80%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 14 / 31 (45.16%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (14 · 1,408 B (1.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00009D00` | 110,324 B (107.7 KiB) | `7.171` bits/B | 0 |
| `0x00004BA4` | 20,752 B (20.3 KiB) | `6.303` bits/B | 0 |
| `0x00000E84` | 6,280 B (6.1 KiB) | `6.013` bits/B | 0 |
| `0x000000C0` | 3,376 B (3.3 KiB) | `6.381` bits/B | 0 |
| `0x00002C48` | 2,760 B (2.7 KiB) | `4.942` bits/B | 0 |

- **Download Asset Map:** [`FMPJ-r0-ec1bd6efabfb1689.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FMPJ-r0-ec1bd6efabfb1689.asset-map.json.gz) (2,467 B (2.4 KiB))

```sh
gzip -dk FMPJ-r0-ec1bd6efabfb1689.asset-map.json.gz && gbakit map verify rom.gba FMPJ-r0-ec1bd6efabfb1689.asset-map.json
gbakit assets export rom.gba --asset-map FMPJ-r0-ec1bd6efabfb1689.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `4` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1021)**
- **Wireless Adapter (RFU_V1021):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1021` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005160`, `0x0054d4`, `0x005630` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000c20`, `0x005478`, `0x005758`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x009ce0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x014950`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x01c7bc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x009cec`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x01c7c8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0007f6` · SDK signatures: `MBOOT` at `0x009ce4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
