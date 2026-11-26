# Doom II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A9DE-r0-2a4c00510638659b.html)** · **[Save Format Map](Doom-II-Save-map)**

- **Full Release Title:** Doom II (USA)
- **Game Code / Family:** `A9DE` / `A9D`
- **Release Key:** `A9DE-r0-2a4c00510638659b`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A9DE-r0-2a4c00510638659b-boot.png) ![Loaded](screenshots/A9DE-r0-2a4c00510638659b-loaded.png) ![Live VRAM Tiles](screenshots/A9DE-r0-2a4c00510638659b-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Doom II Save Map](Doom-II-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/doom-ii/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`
- **Live mGBA VRAM/PRAM Probe (600f):** `456` non-zero tiles · `7` active palettes · VRAM ROM matches: `0/44` · PRAM ROM matches: `0/1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 167,936 B (164.0 KiB) (1.00%) | 781 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 17,856 B (17.4 KiB) (0.11%) | 1 |
| **Unknown** | 16,591,424 B (15.82 MiB) (98.89%) | 748 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 1,530 |
| **Coverage %** | **1.11%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 786 / 1,530 (51.37%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (778 · 121,376 B (118.5 KiB)) · `compress.bios-huffman` (1 · 46,104 B (45.0 KiB)) · `compress.bios-rle` (1 · 264 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001E2380` | 956,472 B (934.1 KiB) | `7.665` bits/B | 0 |
| `0x001443E0` | 566,056 B (552.8 KiB) | `7.581` bits/B | 0 |
| `0x00AFE0A0` | 409,212 B (399.6 KiB) | `6.235` bits/B | 0 |
| `0x00F9FD20` | 355,140 B (346.8 KiB) | `6.681` bits/B | 0 |
| `0x00E68020` | 332,320 B (324.5 KiB) | `6.672` bits/B | 0 |

- **Download Asset Map:** [`A9DE-r0-2a4c00510638659b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A9DE-r0-2a4c00510638659b.asset-map.json.gz) (102,229 B (99.8 KiB))

```sh
gzip -dk A9DE-r0-2a4c00510638659b.asset-map.json.gz && gbakit map verify rom.gba A9DE-r0-2a4c00510638659b.asset-map.json
gbakit assets export rom.gba --asset-map A9DE-r0-2a4c00510638659b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`38` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `5` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `0` `≥200`) · `2,405` relative `u32` TOCs · `149` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x009d68`, `0x020688`, `0x020d84` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x020b90`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x123aec`, `0x1557ea`, `0x19fcfc`, `0x23911a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
