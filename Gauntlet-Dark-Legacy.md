# Gauntlet - Dark Legacy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AYGE-r0-0e047503cb6cbf83.html)** · **[Save Format Map](Gauntlet-Dark-Legacy-Save-map)**

- **Full Release Title:** Gauntlet - Dark Legacy (USA)
- **Game Code / Family:** `AYGE` / `AYG`
- **Release Key:** `AYGE-r0-0e047503cb6cbf83`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AYGE-r0-0e047503cb6cbf83-boot.png) ![Loaded](screenshots/AYGE-r0-0e047503cb6cbf83-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Gauntlet - Dark Legacy Save Map](Gauntlet-Dark-Legacy-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/gauntlet-dark-legacy/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 281,665 B (275.1 KiB) (3.36%) | 300 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 8,106,943 B (7.73 MiB) (96.64%) | 283 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 583 |
| **Coverage %** | **3.36%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 304 / 583 (52.14%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (38 · 214,561 B (209.5 KiB)) · `gfx.gba-palette` (261 · 66,912 B (65.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00230020` | 825,792 B (806.4 KiB) | `4.813` bits/B | 0 |
| `0x006BF670` | 405,684 B (396.2 KiB) | `6.552` bits/B | 0 |
| `0x004E26F8` | 383,628 B (374.6 KiB) | `7.790` bits/B | 0 |
| `0x003333A8` | 380,472 B (371.6 KiB) | `5.232` bits/B | 0 |
| `0x00180228` | 361,580 B (353.1 KiB) | `5.233` bits/B | 0 |

- **Download Asset Map:** [`AYGE-r0-0e047503cb6cbf83.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AYGE-r0-0e047503cb6cbf83.asset-map.json.gz) (40,404 B (39.5 KiB))

```sh
gzip -dk AYGE-r0-0e047503cb6cbf83.asset-map.json.gz && gbakit map verify rom.gba AYGE-r0-0e047503cb6cbf83.asset-map.json
gbakit assets export rom.gba --asset-map AYGE-r0-0e047503cb6cbf83.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `1` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `2` `≥200`) · `86` relative `u32` TOCs · `194` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000f1c`, `0x000f6c`, `0x014b18` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000f20`, `0x014d40`, `0x014ea4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4b6940`, `0x515c9c`, `0x66d920`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
