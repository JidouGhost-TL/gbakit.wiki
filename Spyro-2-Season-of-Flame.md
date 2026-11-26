# Spyro 2 - Season of Flame

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2SE-r0-75c1c3846f0a7e76.html)** · **[Save Format Map](Spyro-2-Season-of-Flame-Save-map)**

- **Full Release Title:** Spyro 2 - Season of Flame (USA)
- **Game Code / Family:** `A2SE` / `A2S`
- **Release Key:** `A2SE-r0-75c1c3846f0a7e76`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/A2SE-r0-75c1c3846f0a7e76-boot.png) ![Loaded](screenshots/A2SE-r0-75c1c3846f0a7e76-loaded.png) ![Live VRAM Tiles](screenshots/A2SE-r0-75c1c3846f0a7e76-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Spyro 2 - Season of Flame Save Map](Spyro-2-Season-of-Flame-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spyro-2-season-of-flame/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `895` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1370` non-zero tiles · `17` active palettes · VRAM ROM matches: `0/174` · PRAM ROM matches: `0/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,869,698 B (1.78 MiB) (22.29%) | 1,466 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 13,604 B (13.3 KiB) (0.16%) | 1 |
| **Unknown** | 6,505,306 B (6.20 MiB) (77.55%) | 1,204 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,671 |
| **Coverage %** | **22.45%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,506 / 2,671 (56.38%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (966 · 1,800,010 B (1.72 MiB)) · `gfx.gba-palette` (498 · 67,296 B (65.7 KiB)) · `audio.m4a-song-table` (1 · 2,200 B (2.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00468020` | 644,560 B (629.5 KiB) | `4.921` bits/B | 0 |
| `0x006677C0` | 624,752 B (610.1 KiB) | `3.953` bits/B | 0 |
| `0x0071FF20` | 356,320 B (348.0 KiB) | `4.911` bits/B | 0 |
| `0x005CBBC4` | 271,484 B (265.1 KiB) | `4.825` bits/B | 0 |
| `0x003C1E64` | 259,236 B (253.2 KiB) | `4.830` bits/B | 0 |

- **Download Asset Map:** [`A2SE-r0-75c1c3846f0a7e76.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2SE-r0-75c1c3846f0a7e76.asset-map.json.gz) (140,463 B (137.2 KiB))

```sh
gzip -dk A2SE-r0-75c1c3846f0a7e76.asset-map.json.gz && gbakit map verify rom.gba A2SE-r0-75c1c3846f0a7e76.asset-map.json
gbakit assets export rom.gba --asset-map A2SE-r0-75c1c3846f0a7e76.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`14` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `29` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `12` · RLE `0x14/15`: `24`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `0` `≥200`) · `2` relative `u32` TOCs · `225` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05ddf0`, `0x0935fc`, `0x19f2ac`, `0x1c4aa2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
