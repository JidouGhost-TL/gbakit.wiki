# Play Novel - Silent Hill

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASHJ-r0-3beab851017b0c95.html)**

- **Full Release Title:** Play Novel - Silent Hill (Japan)
- **Game Code / Family:** `ASHJ` / `ASH`
- **Release Key:** `ASHJ-r0-3beab851017b0c95`
- **Engine / SDK Community:** `comm-010`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ASHJ-r0-3beab851017b0c95-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V110`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 6,696,820 B (6.39 MiB) (79.83%) | 200 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,691,788 B (1.61 MiB) (20.17%) | 195 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 395 |
| **Coverage %** | **79.83%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 212 / 395 (53.67%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 6,659,148 B (6.35 MiB)) · `gfx.gba-palette` (197 · 36,544 B (35.7 KiB)) · `audio.m4a-song-table` (1 · 936 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0007EC3C` | 310,340 B (303.1 KiB) | `7.894` bits/B | 0 |
| `0x00030244` | 263,620 B (257.4 KiB) | `7.868` bits/B | 0 |
| `0x0016E8FC` | 96,804 B (94.5 KiB) | `7.620` bits/B | 0 |
| `0x001934E0` | 70,360 B (68.7 KiB) | `7.645` bits/B | 0 |
| `0x000F0724` | 55,284 B (54.0 KiB) | `6.345` bits/B | 0 |

- **Download Asset Map:** [`ASHJ-r0-3beab851017b0c95.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ASHJ-r0-3beab851017b0c95.asset-map.json.gz) (26,458 B (25.8 KiB))

```sh
gzip -dk ASHJ-r0-3beab851017b0c95.asset-map.json.gz && gbakit map verify rom.gba ASHJ-r0-3beab851017b0c95.asset-map.json
gbakit assets export rom.gba --asset-map ASHJ-r0-3beab851017b0c95.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`3` ASCII strings · `74` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `6` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `1` `≥200`) · `5` relative `u32` TOCs · `380` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x021fac`, `0x0222dc`, `0x022334` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0222e4`, `0x02417c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e680c`, `0x2280be`, `0x22871e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
