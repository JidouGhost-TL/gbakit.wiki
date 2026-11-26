# NFL Blitz 2002

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ABZE-r0-0a4164d428210b93.html)**

- **Full Release Title:** NFL Blitz 2002 (USA)
- **Game Code / Family:** `ABZE` / `ABZ`
- **Release Key:** `ABZE-r0-0a4164d428210b93`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ABZE-r0-0a4164d428210b93-boot.png) ![Live VRAM Tiles](screenshots/ABZE-r0-0a4164d428210b93-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1089` · Compressed Pointer Tables: `35` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `759` non-zero tiles · `16` active palettes · VRAM ROM matches: `3/3` · PRAM ROM matches: `1/1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 839,162 B (819.5 KiB) (20.01%) | 1,593 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 165,132 B (161.3 KiB) (3.94%) | 1 |
| **Unknown** | 3,190,010 B (3.04 MiB) (76.06%) | 1,297 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,891 |
| **Coverage %** | **23.94%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,608 / 2,891 (55.62%) | — |

- **Top Identified Formats:** `compress.bios-rle` (1,083 · 751,418 B (733.8 KiB)) · `gfx.gba-palette` (508 · 81,536 B (79.6 KiB)) · `audio.m4a-song-table` (1 · 6,016 B (5.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000A0424` | 752,012 B (734.4 KiB) | `6.786` bits/B | 0 |
| `0x001D0BB4` | 239,404 B (233.8 KiB) | `3.005` bits/B | 0 |
| `0x0005C818` | 220,040 B (214.9 KiB) | `6.905` bits/B | 0 |
| `0x003AEE34` | 140,580 B (137.3 KiB) | `6.932` bits/B | 0 |
| `0x000440A0` | 100,184 B (97.8 KiB) | `6.395` bits/B | 0 |

- **Download Asset Map:** [`ABZE-r0-0a4164d428210b93.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ABZE-r0-0a4164d428210b93.asset-map.json.gz) (145,617 B (142.2 KiB))

```sh
gzip -dk ABZE-r0-0a4164d428210b93.asset-map.json.gz && gbakit map verify rom.gba ABZE-r0-0a4164d428210b93.asset-map.json
gbakit assets export rom.gba --asset-map ABZE-r0-0a4164d428210b93.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`253` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `7` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `3` `≥200`) · `18` relative `u32` TOCs · `279` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ0123456789` @ `0x20b3d8`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x064ce8`, `0x079ea6`, `0x0ea4be`, `0x102182`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
