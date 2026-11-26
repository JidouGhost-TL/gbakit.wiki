# IK+

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3KE-r0-fe2a07ee47ba1082.html)**

- **Full Release Title:** IK+ (USA)
- **Game Code / Family:** `A3KE` / `A3K`
- **Release Key:** `A3KE-r0-fe2a07ee47ba1082`
- **Engine / SDK Community:** `comm-033`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A3KE-r0-fe2a07ee47ba1082-boot.png) ![Live VRAM Tiles](screenshots/A3KE-r0-fe2a07ee47ba1082-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `1535` non-zero tiles · `16` active palettes · VRAM ROM matches: `185/185` · PRAM ROM matches: `2/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 88,858 B (86.8 KiB) (2.12%) | 254 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,108,503 B (2.96 MiB) (74.11%) | 1 |
| **Unknown** | 996,943 B (973.6 KiB) (23.77%) | 223 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 478 |
| **Coverage %** | **76.23%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 254 / 478 (53.14%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (11 · 50,682 B (49.5 KiB)) · `gfx.gba-palette` (242 · 37,984 B (37.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000CF5B4` | 166,268 B (162.4 KiB) | `6.614` bits/B | 0 |
| `0x00020410` | 141,668 B (138.3 KiB) | `3.356` bits/B | 0 |
| `0x000A0524` | 69,264 B (67.6 KiB) | `1.315` bits/B | 0 |
| `0x00081328` | 43,148 B (42.1 KiB) | `3.229` bits/B | 0 |
| `0x00001480` | 36,884 B (36.0 KiB) | `6.363` bits/B | 0 |

- **Download Asset Map:** [`A3KE-r0-fe2a07ee47ba1082.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A3KE-r0-fe2a07ee47ba1082.asset-map.json.gz) (28,248 B (27.6 KiB))

```sh
gzip -dk A3KE-r0-fe2a07ee47ba1082.asset-map.json.gz && gbakit map verify rom.gba A3KE-r0-fe2a07ee47ba1082.asset-map.json
gbakit assets export rom.gba --asset-map A3KE-r0-fe2a07ee47ba1082.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Minimal / tile-graphic UI text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `1` `≥200`) · `1` relative `u32` TOCs · `74` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
