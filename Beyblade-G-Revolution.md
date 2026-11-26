# Beyblade G-Revolution

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BB2E-r0-c4a568adc896bace.html)** · **[Save Format Map](Beyblade-G-Revolution-Save-map)**

- **Full Release Title:** Beyblade G-Revolution (USA)
- **Game Code / Family:** `BB2E` / `BB2`
- **Release Key:** `BB2E-r0-c4a568adc896bace`
- **Engine / SDK Community:** `comm-017`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Beyblade G-Revolution Save Map](Beyblade-G-Revolution-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/beyblade-g-revolution/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `214` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 624,519 B (609.9 KiB) (14.89%) | 2,630 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 175,488 B (171.4 KiB) (4.18%) | 1 |
| **Unknown** | 3,394,297 B (3.24 MiB) (80.93%) | 2,388 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 5,019 |
| **Coverage %** | **19.07%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,702 / 5,019 (53.84%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (214 · 463,527 B (452.7 KiB)) · `gfx.gba-palette` (2,415 · 160,800 B (157.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00126DBC` | 897,780 B (876.7 KiB) | `7.221` bits/B | 0 |
| `0x00355434` | 523,852 B (511.6 KiB) | `5.580` bits/B | 0 |
| `0x00318298` | 130,408 B (127.4 KiB) | `6.350` bits/B | 0 |
| `0x0000C11C` | 130,276 B (127.2 KiB) | `5.702` bits/B | 0 |
| `0x000D7D60` | 109,172 B (106.6 KiB) | `3.513` bits/B | 0 |

- **Download Asset Map:** [`BB2E-r0-c4a568adc896bace.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BB2E-r0-c4a568adc896bace.asset-map.json.gz) (286,178 B (279.5 KiB))

```sh
gzip -dk BB2E-r0-c4a568adc896bace.asset-map.json.gz && gbakit map verify rom.gba BB2E-r0-c4a568adc896bace.asset-map.json
gbakit assets export rom.gba --asset-map BB2E-r0-c4a568adc896bace.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`8,410` ASCII strings · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `0` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `21` `≥200`) · `9` relative `u32` TOCs · `264` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x06f3cc`, `0x06f408`, `0x06f534` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x06f770`, `0x06f8a0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x008338`, `0x0bdbcc`, `0x0ca426`, `0x0cf2e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
