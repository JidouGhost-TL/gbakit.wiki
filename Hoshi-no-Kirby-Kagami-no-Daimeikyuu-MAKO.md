# Hoshi no Kirby - Kagami no Daimeikyuu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/MAKO-r0-39bad534da751da0.html)**

- **Full Release Title:** Hoshi no Kirby - Kagami no Daimeikyuu (Japan) (Demo) (Kiosk, GameCube)
- **Game Code / Family:** `MAKO` / `MAK`
- **Release Key:** `MAKO-r0-39bad534da751da0`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/MAKO-r0-39bad534da751da0-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `749` · RLE (`0x30`): `39` · Compressed Pointer Tables: `1` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,404,405 B (1.34 MiB) (8.37%) | 2,398 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 6,109,516 B (5.83 MiB) (36.42%) | 1 |
| **Unknown** | 9,263,295 B (8.83 MiB) (55.21%) | 2,234 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,633 |
| **Coverage %** | **44.79%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,587 / 4,633 (55.84%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (750 · 1,096,710 B (1.05 MiB)) · `gfx.gba-palette` (1,603 · 290,336 B (283.5 KiB)) · `compress.bios-rle` (43 · 12,279 B (12.0 KiB)) · `audio.m4a-song-table` (1 · 4,888 B (4.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00646424` | 768,224 B (750.2 KiB) | `4.070` bits/B | 0 |
| `0x00448020` | 471,784 B (460.7 KiB) | `3.555` bits/B | 0 |
| `0x005BD04C` | 471,748 B (460.7 KiB) | `4.206` bits/B | 0 |
| `0x003908BC` | 458,548 B (447.8 KiB) | `3.791` bits/B | 0 |
| `0x00551334` | 441,592 B (431.2 KiB) | `4.221` bits/B | 0 |

- **Download Asset Map:** [`MAKO-r0-39bad534da751da0.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/MAKO-r0-39bad534da751da0.asset-map.json.gz) (263,314 B (257.1 KiB))

```sh
gzip -dk MAKO-r0-39bad534da751da0.asset-map.json.gz && gbakit map verify rom.gba MAKO-r0-39bad534da751da0.asset-map.json
gbakit assets export rom.gba --asset-map MAKO-r0-39bad534da751da0.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`14` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `33` · Huffman `0x13`: `13` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `28` ROM pointer tables (`≥32` entries, `9` `≥200`) · `0` relative `u32` TOCs · `214` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x117d44`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0015dc`, `0x01ae4c`, `0x027bcc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02821c`, `0x028e58`, `0x1169b0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11848e`, `0x12e00e`, `0x220e9c`, `0x24fdbc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
