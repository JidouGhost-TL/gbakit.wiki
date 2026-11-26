# Crazy Taxi - Catch a Ride

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3CE-r0-39996ec9c561f68e.html)**

- **Full Release Title:** Crazy Taxi - Catch a Ride (USA)
- **Game Code / Family:** `A3CE` / `A3C`
- **Release Key:** `A3CE-r0-39996ec9c561f68e`
- **Engine / SDK Community:** `comm-060`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A3CE-r0-39996ec9c561f68e-boot.png) ![Live VRAM Tiles](screenshots/A3CE-r0-39996ec9c561f68e-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1018` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/141` · PRAM ROM matches: `2/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 257,056 B (251.0 KiB) (3.06%) | 1,023 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 62,480 B (61.0 KiB) (0.74%) | 1 |
| **Unknown** | 8,069,072 B (7.70 MiB) (96.19%) | 915 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,939 |
| **Coverage %** | **3.81%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,029 / 1,939 (53.07%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,022 · 256,864 B (250.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006F70D4` | 1,022,748 B (998.8 KiB) | `5.550` bits/B | 0 |
| `0x00630DCC` | 521,904 B (509.7 KiB) | `4.538` bits/B | 0 |
| `0x0043082C` | 327,020 B (319.4 KiB) | `4.768` bits/B | 0 |
| `0x005B1E80` | 320,000 B (312.5 KiB) | `6.439` bits/B | 0 |
| `0x00101020` | 281,616 B (275.0 KiB) | `2.985` bits/B | 0 |

- **Download Asset Map:** [`A3CE-r0-39996ec9c561f68e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A3CE-r0-39996ec9c561f68e.asset-map.json.gz) (111,756 B (109.1 KiB))

```sh
gzip -dk A3CE-r0-39996ec9c561f68e.asset-map.json.gz && gbakit map verify rom.gba A3CE-r0-39996ec9c561f68e.asset-map.json
gbakit assets export rom.gba --asset-map A3CE-r0-39996ec9c561f68e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`163` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `223` ROM pointer tables (`≥32` entries, `5` `≥200`) · `67` relative `u32` TOCs · `247` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2959ba`, `0x2995ee`, `0x29e1a6`, `0x2a8b46`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
