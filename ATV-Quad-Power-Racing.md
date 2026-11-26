# ATV - Quad Power Racing

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AQRE-r0-38a4591cb8d1234e.html)**

- **Full Release Title:** ATV - Quad Power Racing (USA, Europe)
- **Game Code / Family:** `AQRE` / `AQR`
- **Release Key:** `AQRE-r0-38a4591cb8d1234e`
- **Engine / SDK Community:** `comm-023`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AQRE-r0-38a4591cb8d1234e-boot.png) ![Live VRAM Tiles](screenshots/AQRE-r0-38a4591cb8d1234e-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `1318` non-zero tiles · `18` active palettes · VRAM ROM matches: `153/155` · PRAM ROM matches: `1/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,666,124 B (3.50 MiB) (87.41%) | 74 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 528,180 B (515.8 KiB) (12.59%) | 71 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 145 |
| **Coverage %** | **87.41%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 39 / 145 (26.90%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 2,279,036 B (2.17 MiB)) · `studio.piff-rbhf` (36 · 1,381,640 B (1.32 MiB)) · `gfx.gba-palette` (35 · 3,520 B (3.4 KiB)) · `audio.m4a-song-table` (1 · 1,736 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001C3224` | 54,204 B (52.9 KiB) | `6.653` bits/B | 0 |
| `0x001565C8` | 46,004 B (44.9 KiB) | `7.231` bits/B | 0 |
| `0x0012DF1C` | 45,256 B (44.2 KiB) | `6.653` bits/B | 0 |
| `0x000E9414` | 44,856 B (43.8 KiB) | `3.375` bits/B | 0 |
| `0x0013B178` | 44,132 B (43.1 KiB) | `4.759` bits/B | 0 |

- **Download Asset Map:** [`AQRE-r0-38a4591cb8d1234e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AQRE-r0-38a4591cb8d1234e.asset-map.json.gz) (9,818 B (9.6 KiB))

```sh
gzip -dk AQRE-r0-38a4591cb8d1234e.asset-map.json.gz && gbakit map verify rom.gba AQRE-r0-38a4591cb8d1234e.asset-map.json
gbakit assets export rom.gba --asset-map AQRE-r0-38a4591cb8d1234e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `6` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `2` ROM pointer tables (`≥32` entries, `0` `≥200`) · `18` relative `u32` TOCs · `134` OAM metasprite hits · FourCC archives: `PACK`, `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0761e0`, `0x101246`, `0x102a72`, `0x176694`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
