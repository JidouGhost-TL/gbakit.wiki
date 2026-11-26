# Aladdin

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJ6J-r0-8774705c3069564e.html)** · **[Save Format Map](Aladdin-AJ6J-Save-map)**

- **Full Release Title:** Aladdin (Japan)
- **Game Code / Family:** `AJ6J` / `AJ6`
- **Release Key:** `AJ6J-r0-8774705c3069564e`
- **Engine / SDK Community:** `comm-076`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AJ6J-r0-8774705c3069564e-boot.png) ![Loaded](screenshots/AJ6J-r0-8774705c3069564e-loaded.png) ![Live VRAM Tiles](screenshots/AJ6J-r0-8774705c3069564e-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Aladdin Save Map](Aladdin-AJ6J-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/aladdin-aj6j/aladdin-aj6j.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/aladdin-aj6j/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `505` non-zero tiles · `15` active palettes · VRAM ROM matches: `2/57` · PRAM ROM matches: `0/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 73,040 B (71.3 KiB) (1.74%) | 568 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 220,004 B (214.8 KiB) (5.25%) | 1 |
| **Unknown** | 3,901,260 B (3.72 MiB) (93.01%) | 517 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,086 |
| **Coverage %** | **6.99%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 590 / 1,086 (54.33%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (566 · 71,392 B (69.7 KiB)) · `audio.m4a-song-table` (1 · 1,456 B (1.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00092618` | 795,420 B (776.8 KiB) | `6.915` bits/B | 0 |
| `0x001B2754` | 407,240 B (397.7 KiB) | `6.378` bits/B | 0 |
| `0x0016E330` | 279,556 B (273.0 KiB) | `7.091` bits/B | 0 |
| `0x00215E3C` | 215,284 B (210.2 KiB) | `7.148` bits/B | 0 |
| `0x003369A8` | 185,716 B (181.4 KiB) | `6.208` bits/B | 0 |

- **Download Asset Map:** [`AJ6J-r0-8774705c3069564e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AJ6J-r0-8774705c3069564e.asset-map.json.gz) (69,197 B (67.6 KiB))

```sh
gzip -dk AJ6J-r0-8774705c3069564e.asset-map.json.gz && gbakit map verify rom.gba AJ6J-r0-8774705c3069564e.asset-map.json
gbakit assets export rom.gba --asset-map AJ6J-r0-8774705c3069564e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `16` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `17` ROM pointer tables (`≥32` entries, `6` `≥200`) · `0` relative `u32` TOCs · `221` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c55f8`, `0x0fc840`, `0x123eea`, `0x182792`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
