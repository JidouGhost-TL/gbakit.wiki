# Space Invaders

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AIDE-r0-c7c40bc964e62fdd.html)** · **[Save Format Map](Space-Invaders-Save-map)**

- **Full Release Title:** Space Invaders (USA, Europe)
- **Game Code / Family:** `AIDE` / `AID`
- **Release Key:** `AIDE-r0-c7c40bc964e62fdd`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Space Invaders Save Map](Space-Invaders-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/space-invaders/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`
- **DirectSound WaveData PCM:** `2` samples (`0` looped, `119.2 KB` PCM)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 10,688 B (10.4 KiB) (0.25%) | 89 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 206,112 B (201.3 KiB) (4.91%) | 1 |
| **Unknown** | 3,977,504 B (3.79 MiB) (94.83%) | 87 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 177 |
| **Coverage %** | **5.17%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 92 / 177 (51.98%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (88 · 10,496 B (10.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00182448` | 964,268 B (941.7 KiB) | `5.803` bits/B | 0 |
| `0x00291F3C` | 450,756 B (440.2 KiB) | `7.131` bits/B | 0 |
| `0x00367200` | 376,492 B (367.7 KiB) | `6.625` bits/B | 0 |
| `0x00333878` | 210,824 B (205.9 KiB) | `6.951` bits/B | 0 |
| `0x0030082C` | 207,624 B (202.8 KiB) | `6.924` bits/B | 0 |

- **Download Asset Map:** [`AIDE-r0-c7c40bc964e62fdd.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AIDE-r0-c7c40bc964e62fdd.asset-map.json.gz) (11,474 B (11.2 KiB))

```sh
gzip -dk AIDE-r0-c7c40bc964e62fdd.asset-map.json.gz && gbakit map verify rom.gba AIDE-r0-c7c40bc964e62fdd.asset-map.json
gbakit assets export rom.gba --asset-map AIDE-r0-c7c40bc964e62fdd.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`21` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `2` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `0` `≥200`) · `9` relative `u32` TOCs · `238` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x050268`, `0x050350`, `0x0504d0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x050764`, `0x0507ac`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x081db6`, `0x2b9190`, `0x3126c0`, `0x38248a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
