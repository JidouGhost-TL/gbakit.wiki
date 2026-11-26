# Oshaberi Inko Club

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AICJ-r0-284e982f5b7aa3dd.html)**

- **Full Release Title:** Oshaberi Inko Club (Japan) (Beta)
- **Game Code / Family:** `AICJ` / `AIC`
- **Release Key:** `AICJ-r0-284e982f5b7aa3dd`
- **Engine / SDK Community:** `comm-038`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AICJ-r0-284e982f5b7aa3dd-boot.png) ![Live VRAM Tiles](screenshots/AICJ-r0-284e982f5b7aa3dd-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V126`
- **Live mGBA VRAM/PRAM Probe (600f):** `263` non-zero tiles · `3` active palettes · VRAM ROM matches: `33/33` · PRAM ROM matches: `1/1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AICJ` (`AICJ-r0-d58bb4043876d6f0`, header family `AIC`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 57,613 B (56.3 KiB) (0.69%) | 227 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 399,392 B (390.0 KiB) (4.76%) | 1 |
| **Unknown** | 7,931,603 B (7.56 MiB) (94.55%) | 207 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 435 |
| **Coverage %** | **5.45%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 171 / 435 (39.31%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (1 · 25,256 B (24.7 KiB)) · `gfx.gba-palette` (159 · 14,208 B (13.9 KiB)) · `studio.is-asc03` (65 · 13,837 B (13.5 KiB)) · `audio.m4a-song-table` (1 · 4,120 B (4.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001C2538` | 3,520,960 B (3.36 MiB) | `7.656` bits/B | 0 |
| `0x00090720` | 837,004 B (817.4 KiB) | `7.609` bits/B | 0 |
| `0x00162F54` | 390,596 B (381.4 KiB) | `7.636` bits/B | 0 |
| `0x00600C80` | 346,240 B (338.1 KiB) | `5.135` bits/B | 0 |
| `0x00052BE0` | 252,704 B (246.8 KiB) | `7.200` bits/B | 8 |

- **Download Asset Map:** [`AICJ-r0-d58bb4043876d6f0.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AICJ-r0-d58bb4043876d6f0.asset-map.json.gz) (29,791 B (29.1 KiB))

```sh
gzip -dk AICJ-r0-d58bb4043876d6f0.asset-map.json.gz && gbakit map verify rom.gba AICJ-r0-d58bb4043876d6f0.asset-map.json
gbakit assets export rom.gba --asset-map AICJ-r0-d58bb4043876d6f0.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`4` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `8` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `3` `≥200`) · `31` relative `u32` TOCs · `96` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x08df42`, `0x1ccfce`, `0x27f1c0`, `0x378588`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
