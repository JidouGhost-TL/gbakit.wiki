# Famicom Mini 06 - Pac-Man

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FPMJ-r0-526150cadcb7a5a9.html)** · **[Save Format Map](Famicom-Mini-06-Pac-Man-Save-map)**

- **Full Release Title:** Famicom Mini 06 - Pac-Man (Japan) (En)
- **Game Code / Family:** `FPMJ` / `FPM`
- **Release Key:** `FPMJ-r0-526150cadcb7a5a9`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FPMJ-r0-526150cadcb7a5a9-boot.png) ![Loaded](screenshots/FPMJ-r0-526150cadcb7a5a9-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 06 - Pac-Man Save Map](Famicom-Mini-06-Pac-Man-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-06-pac-man/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,664 B (1.6 KiB) (0.16%) | 17 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 901,524 B (880.4 KiB) (85.98%) | 1 |
| **Unknown** | 145,388 B (142.0 KiB) (13.87%) | 17 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 35 |
| **Coverage %** | **86.13%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 17 / 35 (48.57%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (16 · 1,472 B (1.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00010040` | 81,452 B (79.5 KiB) | `7.141` bits/B | 0 |
| `0x00009ED4` | 24,908 B (24.3 KiB) | `7.152` bits/B | 0 |
| `0x00004D94` | 20,724 B (20.2 KiB) | `6.323` bits/B | 0 |
| `0x00001078` | 6,296 B (6.1 KiB) | `6.059` bits/B | 0 |
| `0x00002E4C` | 2,760 B (2.7 KiB) | `4.942` bits/B | 0 |

- **Download Asset Map:** [`FPMJ-r0-526150cadcb7a5a9.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FPMJ-r0-526150cadcb7a5a9.asset-map.json.gz) (2,728 B (2.7 KiB))

```sh
gzip -dk FPMJ-r0-526150cadcb7a5a9.asset-map.json.gz && gbakit map verify rom.gba FPMJ-r0-526150cadcb7a5a9.asset-map.json
gbakit assets export rom.gba --asset-map FPMJ-r0-526150cadcb7a5a9.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `11` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1021)**
- **Wireless Adapter (RFU_V1021):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1021` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005348`, `0x0056b4`, `0x005804` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000e18`, `0x00565c`, `0x00592c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x009eb4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x014c20`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x01cc7c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x009ec0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x01cc88`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0009ee` · SDK signatures: `MBOOT` at `0x009eb8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
