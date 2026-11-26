# Animal Mania - Dokidoki Aishou Check

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AANJ-r0-291e6d7c397ac047.html)** · **[Save Format Map](Animal-Mania-Dokidoki-Aishou-Check-Save-map)**

- **Full Release Title:** Animal Mania - Dokidoki Aishou Check (Japan)
- **Game Code / Family:** `AANJ` / `AAN`
- **Release Key:** `AANJ-r0-291e6d7c397ac047`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AANJ-r0-291e6d7c397ac047-boot.png) ![Loaded](screenshots/AANJ-r0-291e6d7c397ac047-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Animal Mania - Dokidoki Aishou Check Save Map](Animal-Mania-Dokidoki-Aishou-Check-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/animal-mania-dokidoki-aishou-check/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 546,303 B (533.5 KiB) (13.02%) | 850 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 279,677 B (273.1 KiB) (6.67%) | 1 |
| **Unknown** | 3,368,324 B (3.21 MiB) (80.31%) | 787 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,638 |
| **Coverage %** | **19.69%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 858 / 1,638 (52.38%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (213 · 434,567 B (424.4 KiB)) · `gfx.gba-palette` (635 · 110,080 B (107.5 KiB)) · `audio.m4a-song-table` (1 · 1,464 B (1.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0018A138` | 639,324 B (624.3 KiB) | `7.184` bits/B | 8 |
| `0x0030ACAC` | 166,016 B (162.1 KiB) | `5.434` bits/B | 0 |
| `0x002DE76C` | 115,552 B (112.8 KiB) | `5.141` bits/B | 0 |
| `0x0014C828` | 85,476 B (83.5 KiB) | `2.779` bits/B | 0 |
| `0x001709D0` | 69,180 B (67.6 KiB) | `2.518` bits/B | 0 |

- **Download Asset Map:** [`AANJ-r0-291e6d7c397ac047.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AANJ-r0-291e6d7c397ac047.asset-map.json.gz) (95,304 B (93.1 KiB))

```sh
gzip -dk AANJ-r0-291e6d7c397ac047.asset-map.json.gz && gbakit map verify rom.gba AANJ-r0-291e6d7c397ac047.asset-map.json
gbakit assets export rom.gba --asset-map AANJ-r0-291e6d7c397ac047.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`8` ASCII strings · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `34` · LZ77 `0x11/12`: `49` · Huffman `0x13`: `10` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `8` `≥200`) · `0` relative `u32` TOCs · `239` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x007088`, `0x007254`, `0x0072a4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0077d8`, `0x007a98`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cd3cc`, `0x0d6a8e`, `0x0e38b6`, `0x1e19fe`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
