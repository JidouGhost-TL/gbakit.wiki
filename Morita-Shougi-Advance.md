# Morita Shougi Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMSJ-r0-273b390c92cd1436.html)**

- **Full Release Title:** Morita Shougi Advance (Japan)
- **Game Code / Family:** `AMSJ` / `AMS`
- **Release Key:** `AMSJ-r0-273b390c92cd1436`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AMSJ-r0-273b390c92cd1436-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 81,940 B (80.0 KiB) (1.95%) | 186 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,060,388 B (1.96 MiB) (49.12%) | 1 |
| **Unknown** | 2,051,976 B (1.96 MiB) (48.92%) | 181 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 368 |
| **Coverage %** | **51.08%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 193 / 368 (52.45%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 64,932 B (63.4 KiB)) · `gfx.gba-palette` (183 · 15,936 B (15.6 KiB)) · `audio.m4a-song-table` (1 · 880 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0011B7B4` | 333,888 B (326.1 KiB) | `6.689` bits/B | 0 |
| `0x00195C8C` | 189,556 B (185.1 KiB) | `5.588` bits/B | 0 |
| `0x001029D8` | 101,820 B (99.4 KiB) | `6.494` bits/B | 0 |
| `0x001C4120` | 98,100 B (95.8 KiB) | `7.022` bits/B | 0 |
| `0x000ED2CC` | 83,000 B (81.1 KiB) | `6.731` bits/B | 0 |

- **Download Asset Map:** [`AMSJ-r0-273b390c92cd1436.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMSJ-r0-273b390c92cd1436.asset-map.json.gz) (24,890 B (24.3 KiB))

```sh
gzip -dk AMSJ-r0-273b390c92cd1436.asset-map.json.gz && gbakit map verify rom.gba AMSJ-r0-273b390c92cd1436.asset-map.json
gbakit assets export rom.gba --asset-map AMSJ-r0-273b390c92cd1436.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`6` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `2` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `66` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000504`, `0x000534`, `0x00090c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0009bc`, `0x000b1c`, `0x000d0c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
