# Polly Pocket! - Super Splash Island

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AOTE-r0-2416b2c3aa5c3c1a.html)**

- **Full Release Title:** Polly Pocket! - Super Splash Island (USA) (Vivendi)
- **Game Code / Family:** `AOTE` / `AOT`
- **Release Key:** `AOTE-r0-2416b2c3aa5c3c1a`
- **Engine / SDK Community:** `comm-081`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AOTE-r0-2416b2c3aa5c3c1a-boot.png) ![Live VRAM Tiles](screenshots/AOTE-r0-2416b2c3aa5c3c1a-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `6` · RLE (`0x30`): `26` · Compressed Pointer Tables: `3` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `1200` non-zero tiles · `32` active palettes · VRAM ROM matches: `0/67` · PRAM ROM matches: `2/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 379,974 B (371.1 KiB) (9.06%) | 361 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 129,648 B (126.6 KiB) (3.09%) | 1 |
| **Unknown** | 3,684,682 B (3.51 MiB) (87.85%) | 331 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 693 |
| **Coverage %** | **12.15%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 391 / 693 (56.42%) | — |

- **Top Identified Formats:** `compress.bios-rle` (26 · 264,874 B (258.7 KiB)) · `gfx.gba-palette` (328 · 63,776 B (62.3 KiB)) · `compress.bios-lz77` (6 · 51,132 B (49.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000C1138` | 637,884 B (622.9 KiB) | `2.204` bits/B | 0 |
| `0x002D4264` | 501,060 B (489.3 KiB) | `6.181` bits/B | 0 |
| `0x00044CC3` | 384,625 B (375.6 KiB) | `1.200` bits/B | 0 |
| `0x00253F84` | 297,292 B (290.3 KiB) | `4.506` bits/B | 0 |
| `0x001A98A8` | 144,168 B (140.8 KiB) | `2.476` bits/B | 0 |

- **Download Asset Map:** [`AOTE-r0-2416b2c3aa5c3c1a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AOTE-r0-2416b2c3aa5c3c1a.asset-map.json.gz) (44,239 B (43.2 KiB))

```sh
gzip -dk AOTE-r0-2416b2c3aa5c3c1a.asset-map.json.gz && gbakit map verify rom.gba AOTE-r0-2416b2c3aa5c3c1a.asset-map.json
gbakit assets export rom.gba --asset-map AOTE-r0-2416b2c3aa5c3c1a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`555` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `1` `≥200`) · `7` relative `u32` TOCs · `421` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter password`, `password`, `contrase>a`, `contrase~a`, `contrase¤a`, `mot de passe`
