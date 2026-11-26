# Baseball Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ABPE-r0-7a10e01abe25b3c3.html)**

- **Full Release Title:** Baseball Advance (USA)
- **Game Code / Family:** `ABPE` / `ABP`
- **Release Key:** `ABPE-r0-7a10e01abe25b3c3`
- **Engine / SDK Community:** `comm-068`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ABPE-r0-7a10e01abe25b3c3-boot.png) ![Live VRAM Tiles](screenshots/ABPE-r0-7a10e01abe25b3c3-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`
- **Live mGBA VRAM/PRAM Probe (600f):** `1267` non-zero tiles · `24` active palettes · VRAM ROM matches: `148/150` · PRAM ROM matches: `3/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 252,086 B (246.2 KiB) (3.01%) | 1,207 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 26,216 B (25.6 KiB) (0.31%) | 1 |
| **Unknown** | 8,110,306 B (7.73 MiB) (96.68%) | 1,012 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,220 |
| **Coverage %** | **3.32%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,306 / 2,220 (58.83%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,204 · 243,008 B (237.3 KiB)) · `compress.bios-huffman` (1 · 7,838 B (7.7 KiB)) · `audio.m4a-song-table` (1 · 1,048 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0039FA80` | 4,562,712 B (4.35 MiB) | `4.439` bits/B | 0 |
| `0x002D0154` | 261,804 B (255.7 KiB) | `4.104` bits/B | 0 |
| `0x000B10A0` | 249,992 B (244.1 KiB) | `7.100` bits/B | 0 |
| `0x00310200` | 228,864 B (223.5 KiB) | `0.030` bits/B | 0 |
| `0x00080B0C` | 195,316 B (190.7 KiB) | `5.462` bits/B | 8 |

- **Download Asset Map:** [`ABPE-r0-7a10e01abe25b3c3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ABPE-r0-7a10e01abe25b3c3.asset-map.json.gz) (123,892 B (121.0 KiB))

```sh
gzip -dk ABPE-r0-7a10e01abe25b3c3.asset-map.json.gz && gbakit map verify rom.gba ABPE-r0-7a10e01abe25b3c3.asset-map.json
gbakit assets export rom.gba --asset-map ABPE-r0-7a10e01abe25b3c3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`118` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `6` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `3` `≥200`) · `8` relative `u32` TOCs · `403` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x046a04`, `0x046a30`, `0x046b30` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x046e40`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a3c00`, `0x0b8752`, `0x0badb4`, `0x0c1352`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
