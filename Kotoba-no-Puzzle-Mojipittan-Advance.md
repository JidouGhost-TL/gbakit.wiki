# Kotoba no Puzzle - Mojipittan Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8MJ-r0-8801695772e9102c.html)** · **[Save Format Map](Kotoba-no-Puzzle-Mojipittan-Advance-Save-map)**

- **Full Release Title:** Kotoba no Puzzle - Mojipittan Advance (Japan)
- **Game Code / Family:** `A8MJ` / `A8M`
- **Release Key:** `A8MJ-r0-8801695772e9102c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A8MJ-r0-8801695772e9102c-boot.png) ![Loaded](screenshots/A8MJ-r0-8801695772e9102c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kotoba no Puzzle - Mojipittan Advance Save Map](Kotoba-no-Puzzle-Mojipittan-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kotoba-no-puzzle-mojipittan-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,048,548 B (1.95 MiB) (24.42%) | 2,548 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 6,340,060 B (6.05 MiB) (75.58%) | 2,457 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,005 |
| **Coverage %** | **24.42%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,569 / 5,005 (51.33%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 1,888,360 B (1.80 MiB)) · `gfx.gba-palette` (2,544 · 158,208 B (154.5 KiB)) · `compress.bios-huffman` (1 · 1,228 B (1.2 KiB)) · `audio.m4a-song-table` (1 · 560 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000F8DF8` | 5,480,300 B (5.23 MiB) | `6.865` bits/B | 1 |
| `0x00036BA8` | 301,148 B (294.1 KiB) | `4.354` bits/B | 0 |
| `0x00080424` | 67,044 B (65.5 KiB) | `5.554` bits/B | 0 |
| `0x00007C64` | 38,032 B (37.1 KiB) | `6.619` bits/B | 0 |
| `0x0001154C` | 25,344 B (24.8 KiB) | `6.474` bits/B | 0 |

- **Download Asset Map:** [`A8MJ-r0-8801695772e9102c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A8MJ-r0-8801695772e9102c.asset-map.json.gz) (263,577 B (257.4 KiB))

```sh
gzip -dk A8MJ-r0-8801695772e9102c.asset-map.json.gz && gbakit map verify rom.gba A8MJ-r0-8801695772e9102c.asset-map.json
gbakit assets export rom.gba --asset-map A8MJ-r0-8801695772e9102c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`3` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `127` · Huffman `0x13`: `42` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `906` ROM pointer tables (`≥32` entries, `282` `≥200`) · `13` relative `u32` TOCs · `293` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x160658`, `0x1d7e90`, `0x1d8b4a`, `0x1d943c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
