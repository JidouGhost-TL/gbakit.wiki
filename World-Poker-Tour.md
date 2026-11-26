# World Poker Tour

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B26E-r0-754ec69e3e638569.html)**

- **Full Release Title:** World Poker Tour (USA)
- **Game Code / Family:** `B26E` / `B26`
- **Release Key:** `B26E-r0-754ec69e3e638569`
- **Engine / SDK Community:** `comm-086`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B26E-r0-754ec69e3e638569-boot.png) ![Live VRAM Tiles](screenshots/B26E-r0-754ec69e3e638569-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`
- **Live mGBA VRAM/PRAM Probe (600f):** `772` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/133` · PRAM ROM matches: `1/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 137,768 B (134.5 KiB) (3.28%) | 1,093 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 18,248 B (17.8 KiB) (0.44%) | 1 |
| **Unknown** | 4,038,288 B (3.85 MiB) (96.28%) | 1,054 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,148 |
| **Coverage %** | **3.72%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,124 / 2,148 (52.33%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,091 · 135,712 B (132.5 KiB)) · `audio.m4a-song-table` (1 · 1,864 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001B2848` | 728,596 B (711.5 KiB) | `6.576` bits/B | 0 |
| `0x0030F7F4` | 386,484 B (377.4 KiB) | `5.957` bits/B | 0 |
| `0x0036DDC8` | 336,824 B (328.9 KiB) | `5.876` bits/B | 0 |
| `0x00283E6C` | 243,568 B (237.9 KiB) | `6.473` bits/B | 0 |
| `0x003C01A0` | 233,040 B (227.6 KiB) | `6.285` bits/B | 0 |

- **Download Asset Map:** [`B26E-r0-754ec69e3e638569.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B26E-r0-754ec69e3e638569.asset-map.json.gz) (113,796 B (111.1 KiB))

```sh
gzip -dk B26E-r0-754ec69e3e638569.asset-map.json.gz && gbakit map verify rom.gba B26E-r0-754ec69e3e638569.asset-map.json
gbakit assets export rom.gba --asset-map B26E-r0-754ec69e3e638569.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,056` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `0` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `226` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2a0fcc`, `0x2a86d6`, `0x2e48ee`, `0x2ed034`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
