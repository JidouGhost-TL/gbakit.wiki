# GBA Personal Organizer

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/PDA1-r0-93f58bb9bf0f74d9.html)**

- **Full Release Title:** GBA Personal Organizer (USA) (Unl)
- **Game Code / Family:** `PDA1` / `PDA`
- **Release Key:** `PDA1-r0-93f58bb9bf0f74d9`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/PDA1-r0-93f58bb9bf0f74d9-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 32,480 B (31.7 KiB) (3.10%) | 170 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 693,664 B (677.4 KiB) (66.15%) | 1 |
| **Unknown** | 322,432 B (314.9 KiB) (30.75%) | 129 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 300 |
| **Coverage %** | **69.25%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 184 / 300 (61.33%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (169 · 32,288 B (31.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00001B3C` | 87,464 B (85.4 KiB) | `6.548` bits/B | 1 |
| `0x00017104` | 49,576 B (48.4 KiB) | `6.653` bits/B | 0 |
| `0x00041C38` | 12,472 B (12.2 KiB) | `6.238` bits/B | 0 |
| `0x00025174` | 11,488 B (11.2 KiB) | `3.863` bits/B | 0 |
| `0x0004609C` | 10,736 B (10.5 KiB) | `6.183` bits/B | 0 |

- **Download Asset Map:** [`PDA1-r0-93f58bb9bf0f74d9.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/PDA1-r0-93f58bb9bf0f74d9.asset-map.json.gz) (20,587 B (20.1 KiB))

```sh
gzip -dk PDA1-r0-93f58bb9bf0f74d9.asset-map.json.gz && gbakit map verify rom.gba PDA1-r0-93f58bb9bf0f74d9.asset-map.json
gbakit assets export rom.gba --asset-map PDA1-r0-93f58bb9bf0f74d9.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`78` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `222` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Niche & Rare Accessories

- **Detected Accessories:** **Media / PDA Cartridge**
- **Media / PDA Cartridge:** Unlicensed CF media player or PDA cartridge
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.
