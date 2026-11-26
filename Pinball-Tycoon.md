# Pinball Tycoon

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2TE-r0-8703d37ccf8980ab.html)**

- **Full Release Title:** Pinball Tycoon (USA)
- **Game Code / Family:** `A2TE` / `A2T`
- **Release Key:** `A2TE-r0-8703d37ccf8980ab`
- **Engine / SDK Community:** `comm-041`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A2TE-r0-8703d37ccf8980ab-boot.png) ![Live VRAM Tiles](screenshots/A2TE-r0-8703d37ccf8980ab-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `1968` non-zero tiles · `32` active palettes · VRAM ROM matches: `0/246` · PRAM ROM matches: `0/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 5,368 B (5.2 KiB) (0.13%) | 60 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,659,256 B (1.58 MiB) (39.56%) | 1 |
| **Unknown** | 2,529,680 B (2.41 MiB) (60.31%) | 59 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 120 |
| **Coverage %** | **39.69%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 66 / 120 (55.00%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (58 · 4,736 B (4.6 KiB)) · `audio.m4a-song-table` (1 · 440 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00190728` | 732,684 B (715.5 KiB) | `6.443` bits/B | 0 |
| `0x00090928` | 340,560 B (332.6 KiB) | `6.565` bits/B | 0 |
| `0x00101714` | 132,868 B (129.8 KiB) | `7.074` bits/B | 0 |
| `0x00161728` | 125,256 B (122.3 KiB) | `6.468` bits/B | 0 |
| `0x00073858` | 118,960 B (116.2 KiB) | `6.855` bits/B | 0 |

- **Download Asset Map:** [`A2TE-r0-8703d37ccf8980ab.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2TE-r0-8703d37ccf8980ab.asset-map.json.gz) (8,015 B (7.8 KiB))

```sh
gzip -dk A2TE-r0-8703d37ccf8980ab.asset-map.json.gz && gbakit map verify rom.gba A2TE-r0-8703d37ccf8980ab.asset-map.json
gbakit assets export rom.gba --asset-map A2TE-r0-8703d37ccf8980ab.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`18` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `25` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `1` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `108` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
