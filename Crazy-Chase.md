# Crazy Chase

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ACCE-r0-663c9549c4de6c16.html)**

- **Full Release Title:** Crazy Chase (USA)
- **Game Code / Family:** `ACCE` / `ACC`
- **Release Key:** `ACCE-r0-663c9549c4de6c16`
- **Engine / SDK Community:** `comm-035`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ACCE-r0-663c9549c4de6c16-boot.png) ![Live VRAM Tiles](screenshots/ACCE-r0-663c9549c4de6c16-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `102` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `878` non-zero tiles · `32` active palettes · VRAM ROM matches: `0/112` · PRAM ROM matches: `4/4`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,100,983 B (1.05 MiB) (26.25%) | 1,115 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 41,177 B (40.2 KiB) (0.98%) | 1 |
| **Unknown** | 3,052,144 B (2.91 MiB) (72.77%) | 1,035 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,151 |
| **Coverage %** | **27.23%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,144 / 2,151 (53.18%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (103 · 888,793 B (868.0 KiB)) · `gfx.gba-palette` (1,009 · 160,928 B (157.2 KiB)) · `compress.bios-huffman` (1 · 49,254 B (48.1 KiB)) · `audio.m4a-song-table` (1 · 1,816 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002C83A4` | 1,235,843 B (1.18 MiB) | `6.855` bits/B | 8 |
| `0x00277758` | 329,012 B (321.3 KiB) | `4.791` bits/B | 0 |
| `0x00168840` | 98,272 B (96.0 KiB) | `0.076` bits/B | 0 |
| `0x00043C68` | 50,468 B (49.3 KiB) | `6.540` bits/B | 0 |
| `0x00035F60` | 41,188 B (40.2 KiB) | `6.266` bits/B | 0 |

- **Download Asset Map:** [`ACCE-r0-663c9549c4de6c16.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ACCE-r0-663c9549c4de6c16.asset-map.json.gz) (136,779 B (133.6 KiB))

```sh
gzip -dk ACCE-r0-663c9549c4de6c16.asset-map.json.gz && gbakit map verify rom.gba ACCE-r0-663c9549c4de6c16.asset-map.json
gbakit assets export rom.gba --asset-map ACCE-r0-663c9549c4de6c16.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`21` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `26` · Huffman `0x13`: `37` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `18` ROM pointer tables (`≥32` entries, `4` `≥200`) · `0` relative `u32` TOCs · `556` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0decb2`, `0x2dd4c0`, `0x319bfa`, `0x32561c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
