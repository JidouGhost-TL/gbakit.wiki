# Greg Hastings' Tournament Paintball Max'd

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BGQE-r0-10c3c34fc8b02a4c.html)** · **[Save Format Map](Greg-Hastings-Tournament-Paintball-Maxd-Save-map)**

- **Full Release Title:** Greg Hastings' Tournament Paintball Max'd (USA)
- **Game Code / Family:** `BGQE` / `BGQ`
- **Release Key:** `BGQE-r0-10c3c34fc8b02a4c`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BGQE-r0-10c3c34fc8b02a4c-boot.png) ![Loaded](screenshots/BGQE-r0-10c3c34fc8b02a4c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Greg Hastings' Tournament Paintball Max'd Save Map](Greg-Hastings-Tournament-Paintball-Maxd-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/greg-hastings-tournament-paintball-maxd/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 73,696 B (72.0 KiB) (0.44%) | 228 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 6,859,848 B (6.54 MiB) (40.89%) | 1 |
| **Unknown** | 9,843,672 B (9.39 MiB) (58.67%) | 221 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 450 |
| **Coverage %** | **41.33%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 258 / 450 (57.33%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (226 · 66,272 B (64.7 KiB)) · `audio.m4a-song-table` (1 · 7,232 B (7.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006B71A0` | 1,347,168 B (1.28 MiB) | `7.044` bits/B | 0 |
| `0x008508E4` | 1,069,164 B (1.02 MiB) | `5.836` bits/B | 0 |
| `0x0052B700` | 705,724 B (689.2 KiB) | `6.066` bits/B | 0 |
| `0x004D3FAC` | 357,716 B (349.3 KiB) | `6.075` bits/B | 0 |
| `0x00323870` | 349,800 B (341.6 KiB) | `1.429` bits/B | 0 |

- **Download Asset Map:** [`BGQE-r0-10c3c34fc8b02a4c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BGQE-r0-10c3c34fc8b02a4c.asset-map.json.gz) (31,523 B (30.8 KiB))

```sh
gzip -dk BGQE-r0-10c3c34fc8b02a4c.asset-map.json.gz && gbakit map verify rom.gba BGQE-r0-10c3c34fc8b02a4c.asset-map.json
gbakit assets export rom.gba --asset-map BGQE-r0-10c3c34fc8b02a4c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Minimal / tile-graphic UI text (`29` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `1` `≥200`) · `6` relative `u32` TOCs · `158` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4ace06`, `0x881230`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
