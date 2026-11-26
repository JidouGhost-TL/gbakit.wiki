# Mobile Pro Yakyuu - Kantoku no Saihai

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMBJ-r0-184ce017a6e62989.html)**

- **Full Release Title:** Mobile Pro Yakyuu - Kantoku no Saihai (Japan)
- **Game Code / Family:** `AMBJ` / `AMB`
- **Release Key:** `AMBJ-r0-184ce017a6e62989`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AMBJ-r0-184ce017a6e62989-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `236` · RLE (`0x30`): `0` · Compressed Pointer Tables: `4` · SDK Save Tags: `FLASH_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 136,104 B (132.9 KiB) (1.62%) | 1,312 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 15,260 B (14.9 KiB) (0.18%) | 1 |
| **Unknown** | 8,237,244 B (7.86 MiB) (98.20%) | 1,033 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,346 |
| **Coverage %** | **1.80%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,343 / 2,346 (57.25%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,310 · 135,040 B (131.9 KiB)) · `audio.m4a-song-table` (1 · 872 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002E0F40` | 5,354,788 B (5.11 MiB) | `5.083` bits/B | 8 |
| `0x001D39E0` | 1,102,328 B (1.05 MiB) | `3.111` bits/B | 1 |
| `0x0014DDD0` | 94,620 B (92.4 KiB) | `6.417` bits/B | 0 |
| `0x00165368` | 94,284 B (92.1 KiB) | `6.421` bits/B | 0 |
| `0x000D9EB8` | 94,080 B (91.9 KiB) | `6.459` bits/B | 0 |

- **Download Asset Map:** [`AMBJ-r0-184ce017a6e62989.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMBJ-r0-184ce017a6e62989.asset-map.json.gz) (132,354 B (129.3 KiB))

```sh
gzip -dk AMBJ-r0-184ce017a6e62989.asset-map.json.gz && gbakit map verify rom.gba AMBJ-r0-184ce017a6e62989.asset-map.json
gbakit assets export rom.gba --asset-map AMBJ-r0-184ce017a6e62989.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`143` ASCII strings · `125` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `41` ROM pointer tables (`≥32` entries, `7` `≥200`) · `84` relative `u32` TOCs · `369` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_512K`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x1916d8`, `0x191a8c`, `0x191ae4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x191a94`, `0x193bc0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3073e2`, `0x629d24`, `0x637bb6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
