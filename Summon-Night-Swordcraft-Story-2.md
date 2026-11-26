# Summon Night - Swordcraft Story 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSKE-r0-e267f052a3f13853.html)**

- **Full Release Title:** Summon Night - Swordcraft Story 2 (USA)
- **Game Code / Family:** `BSKE` / `BSK`
- **Release Key:** `BSKE-r0-e267f052a3f13853`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BSKE-r0-e267f052a3f13853-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2578` · RLE (`0x30`): `212` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 65,441 B (63.9 KiB) (0.39%) | 481 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 212,908 B (207.9 KiB) (1.27%) | 1 |
| **Unknown** | 16,498,867 B (15.73 MiB) (98.34%) | 461 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 943 |
| **Coverage %** | **1.66%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 508 / 943 (53.87%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (471 · 46,272 B (45.2 KiB)) · `compress.bios-huffman` (6 · 11,152 B (10.9 KiB)) · `audio.m4a-song-table` (1 · 5,800 B (5.7 KiB)) · `compress.bios-lz77` (2 · 2,025 B (2.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00B0ECEC` | 725,700 B (708.7 KiB) | `7.282` bits/B | 0 |
| `0x00C01DF8` | 485,896 B (474.5 KiB) | `7.333` bits/B | 0 |
| `0x005015EC` | 453,908 B (443.3 KiB) | `7.933` bits/B | 0 |
| `0x001E3804` | 393,228 B (384.0 KiB) | `6.859` bits/B | 0 |
| `0x006A8730` | 347,280 B (339.1 KiB) | `7.058` bits/B | 0 |

- **Download Asset Map:** [`BSKE-r0-e267f052a3f13853.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BSKE-r0-e267f052a3f13853.asset-map.json.gz) (63,233 B (61.8 KiB))

```sh
gzip -dk BSKE-r0-e267f052a3f13853.asset-map.json.gz && gbakit map verify rom.gba BSKE-r0-e267f052a3f13853.asset-map.json
gbakit assets export rom.gba --asset-map BSKE-r0-e267f052a3f13853.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`16` ASCII strings · `12` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `30` · Huffman `0x13`: `10` · RLE `0x14/15`: `29`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `1` `≥200`) · `27` relative `u32` TOCs · `164` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x4fcecc`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x007d78`, `0x007e24`, `0x007f5c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x008060`, `0xbe79a4`, `0xd5b468`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b661a`, `0x0c870c`, `0x0cc20e`, `0x1b5fc0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
