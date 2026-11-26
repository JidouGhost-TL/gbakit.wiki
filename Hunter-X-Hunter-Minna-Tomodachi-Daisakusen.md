# Hunter X Hunter - Minna Tomodachi Daisakusen!!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8NJ-r0-ab037389b1357bab.html)**

- **Full Release Title:** Hunter X Hunter - Minna Tomodachi Daisakusen!! (Japan)
- **Game Code / Family:** `A8NJ` / `A8N`
- **Release Key:** `A8NJ-r0-ab037389b1357bab`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A8NJ-r0-ab037389b1357bab-boot.png) ![Live VRAM Tiles](screenshots/A8NJ-r0-ab037389b1357bab-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `1342` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/173` · PRAM ROM matches: `1/2`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `A8NJ` (`A8NJ-r1-dd8c6498ffbb7495`, header family `A8N`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 528,691 B (516.3 KiB) (3.15%) | 602 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 644,919 B (629.8 KiB) (3.84%) | 1 |
| **Unknown** | 15,603,606 B (14.88 MiB) (93.00%) | 582 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 1,185 |
| **Coverage %** | **7.00%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 570 / 1,185 (48.10%) | — |

- **Top Identified Formats:** `audio.konami-sample` (64 · 378,447 B (369.6 KiB)) · `gfx.gba-palette` (533 · 122,176 B (119.3 KiB)) · `compress.bios-huffman` (4 · 27,876 B (27.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00111B3C` | 9,105,092 B (8.68 MiB) | `6.922` bits/B | 0 |
| `0x00BED96C` | 402,984 B (393.5 KiB) | `7.154` bits/B | 0 |
| `0x00D9F54C` | 389,048 B (379.9 KiB) | `7.164` bits/B | 0 |
| `0x00CC111C` | 382,740 B (373.8 KiB) | `7.152` bits/B | 0 |
| `0x00D3373C` | 366,428 B (357.8 KiB) | `7.189` bits/B | 0 |

- **Download Asset Map:** [`A8NJ-r1-dd8c6498ffbb7495.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A8NJ-r1-dd8c6498ffbb7495.asset-map.json.gz) (76,325 B (74.5 KiB))

```sh
gzip -dk A8NJ-r1-dd8c6498ffbb7495.asset-map.json.gz && gbakit map verify rom.gba A8NJ-r1-dd8c6498ffbb7495.asset-map.json
gbakit assets export rom.gba --asset-map A8NJ-r1-dd8c6498ffbb7495.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`11` ASCII strings · `18` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `8` `≥200`) · `5` relative `u32` TOCs · `120` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004220`, `0x004758`, `0x00481c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00425c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1647c0`, `0x3036ea`, `0x3a1be6`, `0x3a3cfe`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
