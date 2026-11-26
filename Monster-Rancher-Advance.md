# Monster Rancher Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMFE-r0-127e6b1c9f28eecf.html)** · **[Save Format Map](Monster-Rancher-Advance-Save-map)**

- **Full Release Title:** Monster Rancher Advance (USA)
- **Game Code / Family:** `AMFE` / `AMF`
- **Release Key:** `AMFE-r0-127e6b1c9f28eecf`
- **Engine / SDK Community:** `comm-058`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AMFE-r0-127e6b1c9f28eecf-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Monster Rancher Advance Save Map](Monster-Rancher-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/monster-rancher-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `52` · RLE (`0x30`): `1504` · Compressed Pointer Tables: `7` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,091,811 B (1.04 MiB) (13.02%) | 1,488 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,322,724 B (1.26 MiB) (15.77%) | 1 |
| **Unknown** | 5,974,073 B (5.70 MiB) (71.22%) | 1,329 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,818 |
| **Coverage %** | **28.78%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,545 / 2,818 (54.83%) | — |

- **Top Identified Formats:** `compress.bios-rle` (652 · 717,233 B (700.4 KiB)) · `compress.bios-lz77` (54 · 252,306 B (246.4 KiB)) · `compress.bios-huffman` (12 · 61,608 B (60.2 KiB)) · `gfx.gba-palette` (768 · 58,656 B (57.3 KiB)) · `audio.m4a-song-table` (1 · 1,816 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004B0830` | 1,904,076 B (1.82 MiB) | `7.160` bits/B | 0 |
| `0x003F2FD0` | 776,256 B (758.1 KiB) | `7.130` bits/B | 0 |
| `0x00364638` | 476,860 B (465.7 KiB) | `7.007` bits/B | 0 |
| `0x0030D93C` | 123,284 B (120.4 KiB) | `6.828` bits/B | 0 |
| `0x003474D8` | 119,104 B (116.3 KiB) | `7.170` bits/B | 0 |

- **Download Asset Map:** [`AMFE-r0-127e6b1c9f28eecf.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMFE-r0-127e6b1c9f28eecf.asset-map.json.gz) (166,474 B (162.6 KiB))

```sh
gzip -dk AMFE-r0-127e6b1c9f28eecf.asset-map.json.gz && gbakit map verify rom.gba AMFE-r0-127e6b1c9f28eecf.asset-map.json
gbakit assets export rom.gba --asset-map AMFE-r0-127e6b1c9f28eecf.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`6` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `8` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `4` `≥200`) · `25` relative `u32` TOCs · `179` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x047818`, `0x047858`, `0x047a6c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x047b58`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x03b4d0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x164bd0`, `0x368530`, `0x38300a`, `0x3ad5dc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
