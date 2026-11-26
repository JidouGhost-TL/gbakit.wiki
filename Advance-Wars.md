# Advance Wars

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AWRE-r0-72f5ad9283aa709e.html)**

- **Full Release Title:** Advance Wars (USA)
- **Game Code / Family:** `AWRE` / `AWR`
- **Release Key:** `AWRE-r0-72f5ad9283aa709e`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `688` · RLE (`0x30`): `25` · Compressed Pointer Tables: `25` · SDK Save Tags: `FLASH_V121`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AWRE` (`AWRE-r1-4dd4bd22441f29b2`, header family `AWR`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,177,153 B (1.12 MiB) (28.07%) | 2,279 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 33,420 B (32.6 KiB) (0.80%) | 1 |
| **Unknown** | 2,983,731 B (2.85 MiB) (71.14%) | 1,952 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 4,232 |
| **Coverage %** | **28.86%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,345 / 4,232 (55.41%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (703 · 878,349 B (857.8 KiB)) · `gfx.gba-palette` (1,547 · 192,544 B (188.0 KiB)) · `compress.bios-rle` (25 · 62,326 B (60.9 KiB)) · `compress.bios-huffman` (1 · 32,958 B (32.2 KiB)) · `rom.multiboot` (1 · 8,984 B (8.8 KiB)) · `audio.m4a-song-table` (1 · 1,800 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001C8DA8` | 307,072 B (299.9 KiB) | `7.429` bits/B | 0 |
| `0x003BD0E0` | 240,788 B (235.1 KiB) | `6.726` bits/B | 2 |
| `0x0018AD3C` | 149,996 B (146.5 KiB) | `7.410` bits/B | 0 |
| `0x001685D4` | 141,128 B (137.8 KiB) | `6.683` bits/B | 0 |
| `0x00213D48` | 123,552 B (120.7 KiB) | `7.050` bits/B | 0 |

- **Download Asset Map:** [`AWRE-r1-4dd4bd22441f29b2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AWRE-r1-4dd4bd22441f29b2.asset-map.json.gz) (229,274 B (223.9 KiB))

```sh
gzip -dk AWRE-r1-4dd4bd22441f29b2.asset-map.json.gz && gbakit map verify rom.gba AWRE-r1-4dd4bd22441f29b2.asset-map.json
gbakit assets export rom.gba --asset-map AWRE-r1-4dd4bd22441f29b2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`5,305` ASCII strings · `29` Shift-JIS runs · `4` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `20` · LZ77 `0x11/12`: `40` · Huffman `0x13`: `8` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `36` ROM pointer tables (`≥32` entries, `5` `≥200`) · `0` relative `u32` TOCs · `238` OAM metasprite hits

### Verified ROM Offsets & Notes (Intelligent Systems / Nintendo · Turn-Based Strategy)

- **Verified Text Encoding:** Plain ASCII null-terminated strings (with 0x0D=NL, 0x0F=end) + residual Shift-JIS Japanese bank
- **String Pointer Table Entry:** `0x27D434`
- **Sample String Offset:** `0x28072C`
- **Asset Pointer Table:** `0x3AE4EC` (3,079 entries)
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x02fe64`, `0x02ff18`, `0x02ff74` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0301c8`, `0x069bfc`, `0x069c60`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x079682`, `0x0d5438`, `0x1dc11e`, `0x1e2f2a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
