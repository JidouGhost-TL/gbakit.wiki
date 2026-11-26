# Medarot Ni Core - Kabuto

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5KJ-r0-4a54c1fe753e1fe8.html)**

- **Full Release Title:** Medarot Ni Core - Kabuto (Japan)
- **Game Code / Family:** `A5KJ` / `A5K`
- **Release Key:** `A5KJ-r0-4a54c1fe753e1fe8`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A5KJ-r0-4a54c1fe753e1fe8-boot.png) ![Live VRAM Tiles](screenshots/A5KJ-r0-4a54c1fe753e1fe8-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2035` · RLE (`0x30`): `0` · Compressed Pointer Tables: `47` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1099` non-zero tiles · `21` active palettes · VRAM ROM matches: `0/141` · PRAM ROM matches: `1/3`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `A5KJ` (`A5KJ-r1-5cee1802871d73e1`, header family `A5K`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,714,625 B (1.64 MiB) (20.44%) | 2,729 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 242,032 B (236.4 KiB) (2.89%) | 1 |
| **Unknown** | 6,431,951 B (6.13 MiB) (76.67%) | 2,394 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,124 |
| **Coverage %** | **23.33%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,956 / 5,124 (57.69%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,716 · 1,421,253 B (1.36 MiB)) · `compress.bios-rle` (2 · 203,740 B (199.0 KiB)) · `gfx.gba-palette` (1,010 · 89,440 B (87.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006D8F7F` | 966,417 B (943.8 KiB) | `7.069` bits/B | 0 |
| `0x0017D9B0` | 468,680 B (457.7 KiB) | `5.986` bits/B | 0 |
| `0x0029045C` | 368,284 B (359.7 KiB) | `7.469` bits/B | 0 |
| `0x003680F0` | 264,608 B (258.4 KiB) | `6.646` bits/B | 0 |
| `0x00458C4C` | 225,000 B (219.7 KiB) | `7.252` bits/B | 2 |

- **Download Asset Map:** [`A5KJ-r1-5cee1802871d73e1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A5KJ-r1-5cee1802871d73e1.asset-map.json.gz) (282,885 B (276.3 KiB))

```sh
gzip -dk A5KJ-r1-5cee1802871d73e1.asset-map.json.gz && gbakit map verify rom.gba A5KJ-r1-5cee1802871d73e1.asset-map.json
gbakit assets export rom.gba --asset-map A5KJ-r1-5cee1802871d73e1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `43` · LZ77 `0x11/12`: `41` · Huffman `0x13`: `20` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `112` ROM pointer tables (`≥32` entries, `40` `≥200`) · `0` relative `u32` TOCs · `160` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002168`, `0x0021e4`, `0x00220c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002518`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1438d6`, `0x14f2ae`, `0x29f0cc`, `0x385b74`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
