# Sky Dancers - They Magically Fly!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4DE-r0-1c3991741b04750e.html)**

- **Full Release Title:** Sky Dancers - They Magically Fly! (USA)
- **Game Code / Family:** `B4DE` / `B4D`
- **Release Key:** `B4DE-r0-1c3991741b04750e`
- **Engine / SDK Community:** `comm-026`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B4DE-r0-1c3991741b04750e-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080a419c)
- **Button Sequence:** `LEFT, A, DOWN, B, UP, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03001EF8` · **ROM Table Address:** `0x080a419c`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B4DE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B4DE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B4DE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 72,384 B (70.7 KiB) (1.73%) | 247 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 651,676 B (636.4 KiB) (15.54%) | 1 |
| **Unknown** | 3,470,244 B (3.31 MiB) (82.74%) | 237 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 485 |
| **Coverage %** | **17.26%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 258 / 485 (53.20%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (246 · 72,192 B (70.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00020E1C` | 487,636 B (476.2 KiB) | `6.650` bits/B | 0 |
| `0x000D0D28` | 389,848 B (380.7 KiB) | `3.889` bits/B | 0 |
| `0x001F051C` | 246,176 B (240.4 KiB) | `0.687` bits/B | 0 |
| `0x000A7F00` | 138,552 B (135.3 KiB) | `4.906` bits/B | 0 |
| `0x002CBA44` | 106,744 B (104.2 KiB) | `6.401` bits/B | 0 |

- **Download Asset Map:** [`B4DE-r0-1c3991741b04750e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B4DE-r0-1c3991741b04750e.asset-map.json.gz) (32,412 B (31.7 KiB))

```sh
gzip -dk B4DE-r0-1c3991741b04750e.asset-map.json.gz && gbakit map verify rom.gba B4DE-r0-1c3991741b04750e.asset-map.json
gbakit assets export rom.gba --asset-map B4DE-r0-1c3991741b04750e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`55` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `1` `≥200`) · `42` relative `u32` TOCs · `464` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter password`, `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00e2a0`, `0x00e430`, `0x00e5f4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00e5ec`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x079040`, `0x08d42c`, `0x08f1ac`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
