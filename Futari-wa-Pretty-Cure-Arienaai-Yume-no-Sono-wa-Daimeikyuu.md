# Futari wa Pretty Cure - Arienaai! Yume no Sono wa Daimeikyuu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFPJ-r0-d11a800f7730d559.html)** · **[Save Format Map](Futari-wa-Pretty-Cure-Arienaai-Yume-no-Sono-wa-Daimeikyuu-Save-map)**

- **Full Release Title:** Futari wa Pretty Cure - Arienaai! Yume no Sono wa Daimeikyuu (Japan)
- **Game Code / Family:** `BFPJ` / `BFP`
- **Release Key:** `BFPJ-r0-d11a800f7730d559`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BFPJ-r0-d11a800f7730d559-boot.png) ![Loaded](screenshots/BFPJ-r0-d11a800f7730d559-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Futari wa Pretty Cure - Arienaai! Yume no Sono wa Daimeikyuu Save Map](Futari-wa-Pretty-Cure-Arienaai-Yume-no-Sono-wa-Daimeikyuu-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/futari-wa-pretty-cure-arienaai-yume-no-sono-wa-daimeikyuu/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `806` · RLE (`0x30`): `0` · Compressed Pointer Tables: `10` · SDK Save Tags: `EEPROM_V124`, `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,966,668 B (3.78 MiB) (94.57%) | 64 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 227,636 B (222.3 KiB) (5.43%) | 60 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 124 |
| **Coverage %** | **94.57%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 65 / 124 (52.42%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 3,953,716 B (3.77 MiB)) · `gfx.gba-palette` (61 · 12,032 B (11.8 KiB)) · `audio.m4a-song-table` (1 · 728 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00015530` | 52,152 B (50.9 KiB) | `6.754` bits/B | 0 |
| `0x0000B000` | 42,256 B (41.3 KiB) | `6.678` bits/B | 0 |
| `0x00003108` | 32,320 B (31.6 KiB) | `6.621` bits/B | 0 |
| `0x00032EE0` | 29,224 B (28.5 KiB) | `1.906` bits/B | 0 |
| `0x00022108` | 24,768 B (24.2 KiB) | `6.636` bits/B | 0 |

- **Download Asset Map:** [`BFPJ-r0-d11a800f7730d559.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BFPJ-r0-d11a800f7730d559.asset-map.json.gz) (7,954 B (7.8 KiB))

```sh
gzip -dk BFPJ-r0-d11a800f7730d559.asset-map.json.gz && gbakit map verify rom.gba BFPJ-r0-d11a800f7730d559.asset-map.json
gbakit assets export rom.gba --asset-map BFPJ-r0-d11a800f7730d559.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`6` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `21` · LZ77 `0x11/12`: `95` · Huffman `0x13`: `7` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `103` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c1f16`, `0x1c1f32`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
