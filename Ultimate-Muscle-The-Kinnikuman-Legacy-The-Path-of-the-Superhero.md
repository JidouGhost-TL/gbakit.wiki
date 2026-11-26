# Ultimate Muscle - The Kinnikuman Legacy - The Path of the Superhero

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AK2E-r0-768d6dd7cc704596.html)** · **[Save Format Map](Ultimate-Muscle-The-Kinnikuman-Legacy-The-Path-of-the-Superhero-Save-map)**

- **Full Release Title:** Ultimate Muscle - The Kinnikuman Legacy - The Path of the Superhero (USA)
- **Game Code / Family:** `AK2E` / `AK2`
- **Release Key:** `AK2E-r0-768d6dd7cc704596`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AK2E-r0-768d6dd7cc704596-boot.png) ![Loaded](screenshots/AK2E-r0-768d6dd7cc704596-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08cb2810)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, L, R, UP, RIGHT, R, L, B, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000064` · **ROM Table Address:** `0x08cb2810`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AK2E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AK2E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AK2E_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ultimate Muscle - The Kinnikuman Legacy - The Path of the Superhero Save Map](Ultimate-Muscle-The-Kinnikuman-Legacy-The-Path-of-the-Superhero-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ultimate-muscle-the-kinnikuman-legacy-the-path-of-the-superhero/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `155` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,773,180 B (1.69 MiB) (10.57%) | 1,477 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 306,801 B (299.6 KiB) (1.83%) | 1 |
| **Unknown** | 14,697,235 B (14.02 MiB) (87.60%) | 1,318 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,796 |
| **Coverage %** | **12.40%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,550 / 2,796 (55.44%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (154 · 1,576,289 B (1.50 MiB)) · `gfx.gba-palette` (1,320 · 186,720 B (182.3 KiB)) · `compress.bios-rle` (1 · 7,211 B (7.0 KiB)) · `audio.m4a-song-table` (1 · 2,768 B (2.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00E98698` | 971,200 B (948.4 KiB) | `6.856` bits/B | 0 |
| `0x00ACACCC` | 272,224 B (265.8 KiB) | `5.817` bits/B | 0 |
| `0x00350020` | 268,256 B (262.0 KiB) | `6.244` bits/B | 0 |
| `0x003C2040` | 254,144 B (248.2 KiB) | `4.211` bits/B | 0 |
| `0x007D8784` | 219,444 B (214.3 KiB) | `5.757` bits/B | 0 |

- **Download Asset Map:** [`AK2E-r0-768d6dd7cc704596.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AK2E-r0-768d6dd7cc704596.asset-map.json.gz) (158,382 B (154.7 KiB))

```sh
gzip -dk AK2E-r0-768d6dd7cc704596.asset-map.json.gz && gbakit map verify rom.gba AK2E-r0-768d6dd7cc704596.asset-map.json
gbakit assets export rom.gba --asset-map AK2E-r0-768d6dd7cc704596.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,936` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `6` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `6` `≥200`) · `19` relative `u32` TOCs · `283` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0xd0fdce`, `0xd19df4`, `0xd40136`, `0xd62468`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
