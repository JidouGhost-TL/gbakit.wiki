# Revenge of Shinobi, The

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3RE-r0-f409136893839ced.html)**

- **Full Release Title:** Revenge of Shinobi, The (USA)
- **Game Code / Family:** `A3RE` / `A3R`
- **Release Key:** `A3RE-r0-f409136893839ced`
- **Engine / SDK Community:** `comm-029`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A3RE-r0-f409136893839ced-boot.png) ![Live VRAM Tiles](screenshots/A3RE-r0-f409136893839ced-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `215` · RLE (`0x30`): `12` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `390` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/49` · PRAM ROM matches: `2/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 121,288 B (118.4 KiB) (1.45%) | 1,622 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 89,796 B (87.7 KiB) (1.07%) | 1 |
| **Unknown** | 8,177,524 B (7.80 MiB) (97.48%) | 1,556 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,179 |
| **Coverage %** | **2.52%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,691 / 3,179 (53.19%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,620 · 120,960 B (118.1 KiB)) · `gba.rom-header` (1 · 192 B) · `audio.m4a-song-table` (1 · 136 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000B5A00` | 444,416 B (434.0 KiB) | `7.317` bits/B | 0 |
| `0x00157DC0` | 237,396 B (231.8 KiB) | `6.180` bits/B | 1 |
| `0x00122220` | 218,796 B (213.7 KiB) | `6.784` bits/B | 0 |
| `0x002AE30C` | 193,708 B (189.2 KiB) | `7.311` bits/B | 0 |
| `0x001DDACC` | 161,496 B (157.7 KiB) | `7.387` bits/B | 3 |

- **Download Asset Map:** [`A3RE-r0-f409136893839ced.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A3RE-r0-f409136893839ced.asset-map.json.gz) (181,736 B (177.5 KiB))

```sh
gzip -dk A3RE-r0-f409136893839ced.asset-map.json.gz && gbakit map verify rom.gba A3RE-r0-f409136893839ced.asset-map.json
gbakit assets export rom.gba --asset-map A3RE-r0-f409136893839ced.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`340` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `11` · RLE `0x14/15`: `26`
- **Scene & Packaging Footprint:** `128` ROM pointer tables (`≥32` entries, `13` `≥200`) · `0` relative `u32` TOCs · `130` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ` @ `0x5daa0`
- **Password UI Strings:** `enter
password`, `enter a password`, `enter password`, `invalid
password`, `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b192e`, `0x0b85d0`, `0x0cf4aa`, `0x0f8c1c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
