# Aladdin

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BADE-r0-8faf7635d203fde1.html)** · **[Save Format Map](Aladdin-BADE-Save-map)**

- **Full Release Title:** Aladdin (USA) (En,Fr,De,Es)
- **Game Code / Family:** `BADE` / `BAD`
- **Release Key:** `BADE-r0-8faf7635d203fde1`
- **Engine / SDK Community:** `comm-076`
- **Battery Save Media:** `None / unknown`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Stage Skip Combo / Unlimited Apples
- **Button Sequence:** `A, LEFT, UP, DOWN, B, START, LEFT, DOWN`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Genie chime sound and stage skips immediately to next area

```sh
gbakit cheat verify BADE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BADE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BADE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Aladdin Save Map](Aladdin-BADE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/aladdin-bade/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 74,096 B (72.4 KiB) (1.77%) | 556 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 206,592 B (201.8 KiB) (4.93%) | 1 |
| **Unknown** | 3,913,616 B (3.73 MiB) (93.31%) | 508 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,065 |
| **Coverage %** | **6.69%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 579 / 1,065 (54.37%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (554 · 72,448 B (70.8 KiB)) · `audio.m4a-song-table` (1 · 1,456 B (1.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00091320` | 800,544 B (781.8 KiB) | `6.918` bits/B | 0 |
| `0x0016E43C` | 412,920 B (403.2 KiB) | `6.889` bits/B | 0 |
| `0x001D3154` | 273,876 B (267.5 KiB) | `6.368` bits/B | 0 |
| `0x00221130` | 169,740 B (165.8 KiB) | `7.069` bits/B | 0 |
| `0x0005D3E4` | 139,544 B (136.3 KiB) | `7.511` bits/B | 8 |

- **Download Asset Map:** [`BADE-r0-8faf7635d203fde1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BADE-r0-8faf7635d203fde1.asset-map.json.gz) (62,828 B (61.4 KiB))

```sh
gzip -dk BADE-r0-8faf7635d203fde1.asset-map.json.gz && gbakit map verify rom.gba BADE-r0-8faf7635d203fde1.asset-map.json
gbakit assets export rom.gba --asset-map BADE-r0-8faf7635d203fde1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `16` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `17` ROM pointer tables (`≥32` entries, `6` `≥200`) · `0` relative `u32` TOCs · `206` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c5704`, `0x0fc94c`, `0x123ff6`, `0x18289e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
