# Inuyasha - Naraku no Wana! Mayoi no Mori no Shoutaijou

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AIYJ-r0-7a9406267b39082d.html)**

- **Full Release Title:** Inuyasha - Naraku no Wana! Mayoi no Mori no Shoutaijou (Japan)
- **Game Code / Family:** `AIYJ` / `AIY`
- **Release Key:** `AIYJ-r0-7a9406267b39082d`
- **Engine / SDK Community:** `comm-039`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AIYJ-r0-7a9406267b39082d-boot.png) ![Live VRAM Tiles](screenshots/AIYJ-r0-7a9406267b39082d-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `1366` non-zero tiles · `20` active palettes · VRAM ROM matches: `9/164` · PRAM ROM matches: `0/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 50,984 B (49.8 KiB) (0.61%) | 259 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 137,872 B (134.6 KiB) (1.64%) | 1 |
| **Unknown** | 8,199,752 B (7.82 MiB) (97.75%) | 252 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 512 |
| **Coverage %** | **2.25%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 266 / 512 (51.95%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (257 · 49,984 B (48.8 KiB)) · `audio.m4a-song-table` (1 · 808 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00558CD8` | 1,701,720 B (1.62 MiB) | `7.832` bits/B | 0 |
| `0x001C89D4` | 1,208,636 B (1.15 MiB) | `7.766` bits/B | 0 |
| `0x0075CEA0` | 526,340 B (514.0 KiB) | `6.649` bits/B | 0 |
| `0x0045F35C` | 525,196 B (512.9 KiB) | `7.591` bits/B | 0 |
| `0x001495E8` | 521,164 B (508.9 KiB) | `7.396` bits/B | 0 |

- **Download Asset Map:** [`AIYJ-r0-7a9406267b39082d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AIYJ-r0-7a9406267b39082d.asset-map.json.gz) (34,216 B (33.4 KiB))

```sh
gzip -dk AIYJ-r0-7a9406267b39082d.asset-map.json.gz && gbakit map verify rom.gba AIYJ-r0-7a9406267b39082d.asset-map.json
gbakit assets export rom.gba --asset-map AIYJ-r0-7a9406267b39082d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `31` · LZ77 `0x11/12`: `48` · Huffman `0x13`: `19` · RLE `0x14/15`: `31`
- **Scene & Packaging Footprint:** `38` ROM pointer tables (`≥32` entries, `2` `≥200`) · `36` relative `u32` TOCs · `188` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x015bc8`, `0x015c4c`, `0x015c80` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x015f60`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x055dca`, `0x0589be`, `0x0984d8`, `0x14adae`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
