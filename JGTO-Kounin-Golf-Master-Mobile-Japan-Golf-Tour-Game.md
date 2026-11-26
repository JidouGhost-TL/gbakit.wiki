# JGTO Kounin Golf Master Mobile - Japan Golf Tour Game

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGMJ-r0-c2453e16a0e610f0.html)**

- **Full Release Title:** JGTO Kounin Golf Master Mobile - Japan Golf Tour Game (Japan)
- **Game Code / Family:** `AGMJ` / `AGM`
- **Release Key:** `AGMJ-r0-c2453e16a0e610f0`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AGMJ-r0-c2453e16a0e610f0-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2009` · RLE (`0x30`): `1` · Compressed Pointer Tables: `111` · SDK Save Tags: `FLASH_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,809,173 B (4.59 MiB) (57.33%) | 2,842 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 108,996 B (106.4 KiB) (1.30%) | 1 |
| **Unknown** | 3,470,439 B (3.31 MiB) (41.37%) | 2,381 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,224 |
| **Coverage %** | **58.63%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,963 / 5,224 (56.72%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (2,169 · 4,714,147 B (4.50 MiB)) · `gfx.gba-palette` (670 · 89,120 B (87.0 KiB)) · `audio.m4a-song-table` (1 · 5,664 B (5.5 KiB)) · `gba.rom-header` (1 · 192 B) · `compress.bios-rle` (1 · 50 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0070DA20` | 447,208 B (436.7 KiB) | `6.652` bits/B | 0 |
| `0x007A4818` | 240,060 B (234.4 KiB) | `7.234` bits/B | 0 |
| `0x006139E0` | 239,864 B (234.2 KiB) | `7.053` bits/B | 0 |
| `0x00672220` | 191,980 B (187.5 KiB) | `7.135` bits/B | 0 |
| `0x006EA870` | 143,760 B (140.4 KiB) | `6.936` bits/B | 0 |

- **Download Asset Map:** [`AGMJ-r0-c2453e16a0e610f0.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AGMJ-r0-c2453e16a0e610f0.asset-map.json.gz) (280,286 B (273.7 KiB))

```sh
gzip -dk AGMJ-r0-c2453e16a0e610f0.asset-map.json.gz && gbakit map verify rom.gba AGMJ-r0-c2453e16a0e610f0.asset-map.json
gbakit assets export rom.gba --asset-map AGMJ-r0-c2453e16a0e610f0.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`30` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `5` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `7` `≥200`) · `6` relative `u32` TOCs · `180` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_512K`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0415bc`, `0x04162c`, `0x041640` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0415d8`, `0x0417a0`, `0x041824`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0bdc84`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x234e2a`, `0x23aedc`, `0x2f98c2`, `0x30ceb4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
