# SpongeBob SquarePants - SuperSponge

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASPE-r0-e4e37b9b4213ffd3.html)**

- **Full Release Title:** SpongeBob SquarePants - SuperSponge (USA, Europe)
- **Game Code / Family:** `ASPE` / `ASP`
- **Release Key:** `ASPE-r0-e4e37b9b4213ffd3`
- **Engine / SDK Community:** `comm-044`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ASPE-r0-e4e37b9b4213ffd3-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Level Select / All Suits Unlocked
- **Button Sequence:** `RIGHT, RIGHT, LEFT, LEFT, UP, DOWN, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02002000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Web-shooter sound effect and Level Select menu displayed

```sh
gbakit cheat verify ASPE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ASPE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ASPE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `53` · RLE (`0x30`): `26` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,162,330 B (1.11 MiB) (27.71%) | 221 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 195,956 B (191.4 KiB) (4.67%) | 1 |
| **Unknown** | 2,836,018 B (2.70 MiB) (67.62%) | 195 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 417 |
| **Coverage %** | **32.38%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 226 / 417 (54.20%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (44 · 1,145,018 B (1.09 MiB)) · `gfx.gba-palette` (175 · 16,160 B (15.8 KiB)) · `audio.m4a-song-table` (1 · 960 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00140428` | 233,700 B (228.2 KiB) | `4.846` bits/B | 0 |
| `0x0008EA28` | 203,232 B (198.5 KiB) | `4.824` bits/B | 0 |
| `0x00220820` | 130,784 B (127.7 KiB) | `4.540` bits/B | 0 |
| `0x001E0844` | 129,000 B (126.0 KiB) | `4.769` bits/B | 0 |
| `0x00121020` | 127,976 B (125.0 KiB) | `4.560` bits/B | 0 |

- **Download Asset Map:** [`ASPE-r0-e4e37b9b4213ffd3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ASPE-r0-e4e37b9b4213ffd3.asset-map.json.gz) (24,914 B (24.3 KiB))

```sh
gzip -dk ASPE-r0-e4e37b9b4213ffd3.asset-map.json.gz && gbakit map verify rom.gba ASPE-r0-e4e37b9b4213ffd3.asset-map.json
gbakit assets export rom.gba --asset-map ASPE-r0-e4e37b9b4213ffd3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`126` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `7` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `2` `≥200`) · `1` relative `u32` TOCs · `133` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet + Static Password Table (`vowelfree_alpha_and_static_table`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ` @ `0x2769c8`
- **Static Password Table(s):** `0x1f264`
- **Password UI Strings:** `enter a password`, `invalid password`, `password`
- **Verified Deep Dive (Climax / THQ):** `static_lookup_table_vowelfree`
- **Verified Format:** 4-char · 20 entries (stride 8 B)
- **Verified ROM Offsets:** Static Table @ `0x01f264` (e.g. `WMBT`, `JRST`, `PYHS`, `LKKV`, `CNXK`)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03a712`, `0x03ae82`, `0x054c4e`, `0x29963e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
