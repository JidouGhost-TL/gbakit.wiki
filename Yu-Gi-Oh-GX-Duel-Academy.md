# Yu-Gi-Oh! GX - Duel Academy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BYGE-r0-0c2f606986c84d58.html)**

- **Full Release Title:** Yu-Gi-Oh! GX - Duel Academy (USA)
- **Game Code / Family:** `BYGE` / `BYG`
- **Release Key:** `BYGE-r0-0c2f606986c84d58`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `None / unknown`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x097f455c)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000F44` · **ROM Table Address:** `0x097f455c`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BYGE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BYGE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BYGE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 5,882,956 B (5.61 MiB) (17.53%) | 2,780 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 27,671,476 B (26.39 MiB) (82.47%) | 2,721 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 5,501 |
| **Coverage %** | **17.53%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,654 / 5,501 (48.25%) | — |

- **Top Identified Formats:** `audio.konami-sample` (209 · 4,809,324 B (4.59 MiB)) · `gfx.gba-palette` (2,570 · 1,073,440 B (1.02 MiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x010401FC` | 16,514,564 B (15.75 MiB) | `7.569` bits/B | 1 |
| `0x007A8820` | 149,236 B (145.7 KiB) | `7.884` bits/B | 0 |
| `0x00F5A0BC` | 105,736 B (103.3 KiB) | `7.430` bits/B | 0 |
| `0x00BAA728` | 72,600 B (70.9 KiB) | `5.822` bits/B | 0 |
| `0x00B87EA8` | 65,024 B (63.5 KiB) | `5.894` bits/B | 0 |

- **Download Asset Map:** [`BYGE-r0-0c2f606986c84d58.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BYGE-r0-0c2f606986c84d58.asset-map.json.gz) (345,205 B (337.1 KiB))

```sh
gzip -dk BYGE-r0-0c2f606986c84d58.asset-map.json.gz && gbakit map verify rom.gba BYGE-r0-0c2f606986c84d58.asset-map.json
gbakit assets export rom.gba --asset-map BYGE-r0-0c2f606986c84d58.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`8,382` ASCII strings · `33` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `59` ROM pointer tables (`≥32` entries, `5` `≥200`) · `973` relative `u32` TOCs · `198` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x027d78`, `0x0c8204`, `0x0dc1c8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0ddab4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x24a698`, `0x379002`, `0x38e29e`, `0x1807fa8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
