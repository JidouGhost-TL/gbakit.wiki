# Rugrats - Go Wild

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5WE-r0-b78de165e88a1824.html)**

- **Full Release Title:** Rugrats - Go Wild (USA, Europe)
- **Game Code / Family:** `A5WE` / `A5W`
- **Release Key:** `A5WE-r0-b78de165e88a1824`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A5WE-r0-b78de165e88a1824-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x0804a77c)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02027090` · **ROM Table Address:** `0x0804a77c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A5WE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A5WE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A5WE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 552,233 B (539.3 KiB) (13.17%) | 1,428 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 108,361 B (105.8 KiB) (2.58%) | 1 |
| **Unknown** | 3,533,710 B (3.37 MiB) (84.25%) | 1,366 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,795 |
| **Coverage %** | **15.75%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,402 / 2,795 (50.16%) | — |

- **Top Identified Formats:** `audio.konami-sample` (80 · 384,137 B (375.1 KiB)) · `gfx.gba-palette` (1,347 · 167,904 B (164.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0033052C` | 133,564 B (130.4 KiB) | `2.304` bits/B | 0 |
| `0x001EBB5C` | 82,768 B (80.8 KiB) | `5.211` bits/B | 1 |
| `0x0020C91C` | 70,680 B (69.0 KiB) | `4.178` bits/B | 1 |
| `0x001C7CF4` | 50,380 B (49.2 KiB) | `1.530` bits/B | 0 |
| `0x001D41E0` | 48,684 B (47.5 KiB) | `6.661` bits/B | 0 |

- **Download Asset Map:** [`A5WE-r0-b78de165e88a1824.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A5WE-r0-b78de165e88a1824.asset-map.json.gz) (151,274 B (147.7 KiB))

```sh
gzip -dk A5WE-r0-b78de165e88a1824.asset-map.json.gz && gbakit map verify rom.gba A5WE-r0-b78de165e88a1824.asset-map.json
gbakit assets export rom.gba --asset-map A5WE-r0-b78de165e88a1824.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`196` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `3` `≥200`) · `7` relative `u32` TOCs · `858` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ` @ `0x49bf4`
- **Password UI Strings:** `enter password`, `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2fda12`, `0x2fdf00`, `0x2fe06a`, `0x2fe74e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
