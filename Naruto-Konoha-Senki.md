# Naruto - Konoha Senki

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AUEJ-r0-c752e859f94492af.html)**

- **Full Release Title:** Naruto - Konoha Senki (Japan)
- **Game Code / Family:** `AUEJ` / `AUE`
- **Release Key:** `AUEJ-r0-c752e859f94492af`
- **Engine / SDK Community:** `comm-056`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AUEJ-r0-c752e859f94492af-boot.png) ![Live VRAM Tiles](screenshots/AUEJ-r0-c752e859f94492af-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `818` · RLE (`0x30`): `0` · Compressed Pointer Tables: `5` · SDK Save Tags: `SRAM_F_V103`
- **Live mGBA VRAM/PRAM Probe (600f):** `840` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/102` · PRAM ROM matches: `1/3`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AUEJ` (`AUEJ-r1-83c92bed39f710bc`, header family `AUE`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,837,010 B (1.75 MiB) (21.90%) | 1,454 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,431,120 B (2.32 MiB) (28.98%) | 1 |
| **Unknown** | 4,120,478 B (3.93 MiB) (49.12%) | 1,195 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,650 |
| **Coverage %** | **50.88%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,509 / 2,650 (56.94%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (842 · 1,719,800 B (1.64 MiB)) · `compress.bios-rle` (1 · 89,538 B (87.4 KiB)) · `gfx.gba-palette` (609 · 26,208 B (25.6 KiB)) · `audio.m4a-song-table` (1 · 1,272 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00481EE8` | 767,724 B (749.7 KiB) | `6.051` bits/B | 0 |
| `0x0055362E` | 276,738 B (270.3 KiB) | `0.280` bits/B | 0 |
| `0x00031078` | 127,672 B (124.7 KiB) | `5.270` bits/B | 0 |
| `0x0046608C` | 114,236 B (111.6 KiB) | `6.712` bits/B | 8 |
| `0x00084890` | 74,564 B (72.8 KiB) | `6.694` bits/B | 0 |

- **Download Asset Map:** [`AUEJ-r1-83c92bed39f710bc.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AUEJ-r1-83c92bed39f710bc.asset-map.json.gz) (130,480 B (127.4 KiB))

```sh
gzip -dk AUEJ-r1-83c92bed39f710bc.asset-map.json.gz && gbakit map verify rom.gba AUEJ-r1-83c92bed39f710bc.asset-map.json
gbakit assets export rom.gba --asset-map AUEJ-r1-83c92bed39f710bc.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `3` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `51` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `86` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x06208c`, `0x06210c`, `0x062138` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0624a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cfc4e`, `0x12b220`, `0x33eeae`, `0x34efd2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
