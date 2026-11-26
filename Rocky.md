# Rocky

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AR8E-r0-d772fa74664726a4.html)**

- **Full Release Title:** Rocky (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `AR8E` / `AR8`
- **Release Key:** `AR8E-r0-d772fa74664726a4`
- **Engine / SDK Community:** `comm-082`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AR8E-r0-d772fa74664726a4-boot.png) ![Live VRAM Tiles](screenshots/AR8E-r0-d772fa74664726a4-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `15` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`, `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `538` non-zero tiles · `16` active palettes · VRAM ROM matches: `51/55` · PRAM ROM matches: `0/1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 63,458 B (62.0 KiB) (0.76%) | 304 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 130,676 B (127.6 KiB) (1.56%) | 1 |
| **Unknown** | 8,194,474 B (7.81 MiB) (97.69%) | 294 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 599 |
| **Coverage %** | **2.31%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 309 / 599 (51.59%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (302 · 60,064 B (58.7 KiB)) · `compress.bios-huffman` (1 · 3,202 B (3.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00544574` | 927,136 B (905.4 KiB) | `7.310` bits/B | 0 |
| `0x00626B34` | 496,844 B (485.2 KiB) | `7.266` bits/B | 0 |
| `0x00154444` | 445,924 B (435.5 KiB) | `5.125` bits/B | 0 |
| `0x007888A0` | 358,636 B (350.2 KiB) | `7.068` bits/B | 0 |
| `0x004F1E68` | 337,644 B (329.7 KiB) | `5.300` bits/B | 0 |

- **Download Asset Map:** [`AR8E-r0-d772fa74664726a4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AR8E-r0-d772fa74664726a4.asset-map.json.gz) (41,820 B (40.8 KiB))

```sh
gzip -dk AR8E-r0-d772fa74664726a4.asset-map.json.gz && gbakit map verify rom.gba AR8E-r0-d772fa74664726a4.asset-map.json
gbakit assets export rom.gba --asset-map AR8E-r0-d772fa74664726a4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`271` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `1` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `0` `≥200`) · `224` relative `u32` TOCs · `300` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
