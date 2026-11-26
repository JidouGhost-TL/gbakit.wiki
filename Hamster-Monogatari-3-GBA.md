# Hamster Monogatari 3 GBA

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A83J-r0-dd0d85575923f27d.html)**

- **Full Release Title:** Hamster Monogatari 3 GBA (Japan)
- **Game Code / Family:** `A83J` / `A83`
- **Release Key:** `A83J-r0-dd0d85575923f27d`
- **Engine / SDK Community:** `comm-012`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A83J-r0-dd0d85575923f27d-boot.png) ![Live VRAM Tiles](screenshots/A83J-r0-dd0d85575923f27d-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `987` non-zero tiles · `15` active palettes · VRAM ROM matches: `101/121` · PRAM ROM matches: `0/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 56,656 B (55.3 KiB) (0.68%) | 273 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 66,776 B (65.2 KiB) (0.80%) | 1 |
| **Unknown** | 8,265,176 B (7.88 MiB) (98.53%) | 267 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 541 |
| **Coverage %** | **1.47%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 294 / 541 (54.34%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (271 · 53,312 B (52.1 KiB)) · `audio.m4a-song-table` (1 · 3,152 B (3.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00450020` | 1,061,672 B (1.01 MiB) | `3.715` bits/B | 0 |
| `0x00553368` | 661,476 B (646.0 KiB) | `4.046` bits/B | 0 |
| `0x0072CBEC` | 479,428 B (468.2 KiB) | `3.346` bits/B | 0 |
| `0x005F4B6C` | 373,892 B (365.1 KiB) | `3.896` bits/B | 0 |
| `0x006D01F0` | 349,152 B (341.0 KiB) | `6.180` bits/B | 0 |

- **Download Asset Map:** [`A83J-r0-dd0d85575923f27d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A83J-r0-dd0d85575923f27d.asset-map.json.gz) (34,792 B (34.0 KiB))

```sh
gzip -dk A83J-r0-dd0d85575923f27d.asset-map.json.gz && gbakit map verify rom.gba A83J-r0-dd0d85575923f27d.asset-map.json
gbakit assets export rom.gba --asset-map A83J-r0-dd0d85575923f27d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`10` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `3` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `0` `≥200`) · `215` relative `u32` TOCs · `350` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01a570`, `0x01a68c`, `0x01aa58` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01a688`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
