# 2 Games in 1 - Rugrats - Go Wild + SpongeBob SquarePants - SuperSponge

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRSP-r0-e29dfc72286dae6d.html)**

- **Full Release Title:** 2 Games in 1 - Rugrats - Go Wild + SpongeBob SquarePants - SuperSponge (Europe)
- **Game Code / Family:** `BRSP` / `BRS`
- **Release Key:** `BRSP-r0-e29dfc72286dae6d`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BRSP-r0-e29dfc72286dae6d-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x0804a77c)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000001` · **ROM Table Address:** `0x0804a77c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BRSP
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BRSP_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BRSP_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `53` · RLE (`0x30`): `26` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,348,058 B (1.29 MiB) (16.07%) | 1,600 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 134,075 B (130.9 KiB) (1.60%) | 1 |
| **Unknown** | 6,906,475 B (6.59 MiB) (82.33%) | 1,511 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,112 |
| **Coverage %** | **17.67%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,663 / 3,112 (53.44%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (44 · 1,145,018 B (1.09 MiB)) · `gfx.gba-palette` (1,554 · 201,888 B (197.2 KiB)) · `audio.m4a-song-table` (1 · 960 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00383240` | 513,280 B (501.2 KiB) | `5.699` bits/B | 0 |
| `0x006031A4` | 389,640 B (380.5 KiB) | `4.739` bits/B | 0 |
| `0x0051103C` | 327,396 B (319.7 KiB) | `4.739` bits/B | 0 |
| `0x005C1D34` | 260,000 B (253.9 KiB) | `4.949` bits/B | 0 |
| `0x00463F2C` | 198,168 B (193.5 KiB) | `6.095` bits/B | 0 |

- **Download Asset Map:** [`BRSP-r0-e29dfc72286dae6d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BRSP-r0-e29dfc72286dae6d.asset-map.json.gz) (182,335 B (178.1 KiB))

```sh
gzip -dk BRSP-r0-e29dfc72286dae6d.asset-map.json.gz && gbakit map verify rom.gba BRSP-r0-e29dfc72286dae6d.asset-map.json
gbakit assets export rom.gba --asset-map BRSP-r0-e29dfc72286dae6d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`322` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `5` `≥200`) · `27` relative `u32` TOCs · `493` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet + Static Password Table (`vowelfree_alpha_and_static_table`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ` @ `0x49bf4`
- **Static Password Table(s):** `0x41f264`
- **Password UI Strings:** `enter a password`, `enter password`, `invalid password`, `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2fda12`, `0x2fdf00`, `0x2fe06a`, `0x2fe74e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
