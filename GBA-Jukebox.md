# GBA Jukebox

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ZMPE-r0-a749cf04771966c3.html)**

- **Full Release Title:** GBA Jukebox (USA)
- **Game Code / Family:** `ZMPE` / `ZMP`
- **Release Key:** `ZMPE-r0-a749cf04771966c3`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ZMPE-r0-a749cf04771966c3-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 16,013 B (15.6 KiB) (0.38%) | 84 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,265,684 B (3.11 MiB) (77.86%) | 1 |
| **Unknown** | 912,607 B (891.2 KiB) (21.76%) | 84 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 169 |
| **Coverage %** | **78.24%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 128 / 169 (75.74%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1 · 9,725 B (9.5 KiB)) · `gfx.gba-palette` (81 · 5,472 B (5.3 KiB)) · `studio.riff-scr` (1 · 624 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0009FB3C` | 274,480 B (268.0 KiB) | `6.092` bits/B | 8 |
| `0x000458F8` | 157,344 B (153.7 KiB) | `5.062` bits/B | 0 |
| `0x000192E5` | 137,587 B (134.4 KiB) | `5.654` bits/B | 0 |
| `0x0006C1A0` | 100,008 B (97.7 KiB) | `2.888` bits/B | 0 |
| `0x0000779C` | 35,844 B (35.0 KiB) | `6.536` bits/B | 1 |

- **Download Asset Map:** [`ZMPE-r0-a749cf04771966c3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ZMPE-r0-a749cf04771966c3.asset-map.json.gz) (11,668 B (11.4 KiB))

```sh
gzip -dk ZMPE-r0-a749cf04771966c3.asset-map.json.gz && gbakit map verify rom.gba ZMPE-r0-a749cf04771966c3.asset-map.json
gbakit assets export rom.gba --asset-map ZMPE-r0-a749cf04771966c3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`57` ASCII strings · `43` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `112` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Play-Yan / MP3 Player**
- **Play-Yan / MP3 Player:** Official Nintendo / Kemco SD-card MP3 audio player cartridge
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.
