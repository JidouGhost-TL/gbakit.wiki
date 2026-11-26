# AirForce Delta Storm

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AAKE-r0-eaa3e8311569f86a.html)**

- **Full Release Title:** AirForce Delta Storm (USA) (En,Ja,Fr,De)
- **Game Code / Family:** `AAKE` / `AAK`
- **Release Key:** `AAKE-r0-eaa3e8311569f86a`
- **Engine / SDK Community:** `comm-066`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AAKE-r0-eaa3e8311569f86a-boot.png) ![Live VRAM Tiles](screenshots/AAKE-r0-eaa3e8311569f86a-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `375` non-zero tiles · `5` active palettes · VRAM ROM matches: `0/48` · PRAM ROM matches: `0/1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 34,992 B (34.2 KiB) (0.83%) | 216 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 92,015 B (89.9 KiB) (2.19%) | 1 |
| **Unknown** | 4,067,297 B (3.88 MiB) (96.97%) | 215 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 432 |
| **Coverage %** | **3.03%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 253 / 432 (58.56%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (214 · 33,728 B (32.9 KiB)) · `audio.m4a-song-table` (1 · 1,072 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0020594C` | 444,116 B (433.7 KiB) | `2.065` bits/B | 1 |
| `0x00118838` | 271,072 B (264.7 KiB) | `7.171` bits/B | 0 |
| `0x00272040` | 251,624 B (245.7 KiB) | `2.450` bits/B | 0 |
| `0x000A0F34` | 193,340 B (188.8 KiB) | `7.036` bits/B | 0 |
| `0x0019809C` | 164,576 B (160.7 KiB) | `7.274` bits/B | 0 |

- **Download Asset Map:** [`AAKE-r0-eaa3e8311569f86a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AAKE-r0-eaa3e8311569f86a.asset-map.json.gz) (27,474 B (26.8 KiB))

```sh
gzip -dk AAKE-r0-eaa3e8311569f86a.asset-map.json.gz && gbakit map verify rom.gba AAKE-r0-eaa3e8311569f86a.asset-map.json
gbakit assets export rom.gba --asset-map AAKE-r0-eaa3e8311569f86a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `3` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `0` `≥200`) · `6` relative `u32` TOCs · `285` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x077dfa`, `0x0e08d2`, `0x1ca2aa`, `0x2dc41e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
