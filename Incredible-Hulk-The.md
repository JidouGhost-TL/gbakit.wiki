# Incredible Hulk, The

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHLE-r0-e00e5da3e7ce3729.html)** · **[Save Format Map](Incredible-Hulk-The-Save-map)**

- **Full Release Title:** Incredible Hulk, The (USA)
- **Game Code / Family:** `AHLE` / `AHL`
- **Release Key:** `AHLE-r0-e00e5da3e7ce3729`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Incredible Hulk, The Save Map](Incredible-Hulk-The-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/incredible-hulk-the/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 67,392 B (65.8 KiB) (0.80%) | 301 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 33,556 B (32.8 KiB) (0.40%) | 1 |
| **Unknown** | 8,287,660 B (7.90 MiB) (98.80%) | 278 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 580 |
| **Coverage %** | **1.20%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 309 / 580 (53.28%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (300 · 67,200 B (65.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00063A08` | 644,616 B (629.5 KiB) | `7.268` bits/B | 0 |
| `0x0035CA90` | 614,680 B (600.3 KiB) | `7.939` bits/B | 0 |
| `0x001AB73C` | 511,052 B (499.1 KiB) | `7.765` bits/B | 0 |
| `0x00415680` | 502,668 B (490.9 KiB) | `4.852` bits/B | 0 |
| `0x00577364` | 343,708 B (335.7 KiB) | `5.407` bits/B | 0 |

- **Download Asset Map:** [`AHLE-r0-e00e5da3e7ce3729.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AHLE-r0-e00e5da3e7ce3729.asset-map.json.gz) (36,755 B (35.9 KiB))

```sh
gzip -dk AHLE-r0-e00e5da3e7ce3729.asset-map.json.gz && gbakit map verify rom.gba AHLE-r0-e00e5da3e7ce3729.asset-map.json
gbakit assets export rom.gba --asset-map AHLE-r0-e00e5da3e7ce3729.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`72` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `2` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `0` `≥200`) · `132` relative `u32` TOCs · `171` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x012d64`, `0x016e30`, `0x016e54` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x016770`, `0x017084`, `0x017264`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c413a`, `0x2090de`, `0x2af520`, `0x2bc10c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
