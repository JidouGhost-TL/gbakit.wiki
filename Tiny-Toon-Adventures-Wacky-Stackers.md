# Tiny Toon Adventures - Wacky Stackers

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AWSE-r0-f8d9603ab28d4f9f.html)**

- **Full Release Title:** Tiny Toon Adventures - Wacky Stackers (USA)
- **Game Code / Family:** `AWSE` / `AWS`
- **Release Key:** `AWSE-r0-f8d9603ab28d4f9f`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AWSE-r0-f8d9603ab28d4f9f-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08022510)
- **Button Sequence:** `UP, UP, UP, LEFT, RIGHT, START, SELECT, B, A, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030001FC` · **ROM Table Address:** `0x08022510`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AWSE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AWSE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AWSE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 845,909 B (826.1 KiB) (20.17%) | 300 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 366,488 B (357.9 KiB) (8.74%) | 1 |
| **Unknown** | 2,981,907 B (2.84 MiB) (71.09%) | 289 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 590 |
| **Coverage %** | **28.91%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 244 / 590 (41.36%) | — |

- **Top Identified Formats:** `audio.konami-sample` (68 · 786,485 B (768.1 KiB)) · `gfx.gba-palette` (231 · 59,232 B (57.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00226C14` | 413,472 B (403.8 KiB) | `5.347` bits/B | 0 |
| `0x00151030` | 151,036 B (147.5 KiB) | `3.428` bits/B | 0 |
| `0x0035CB2C` | 94,560 B (92.3 KiB) | `6.243` bits/B | 0 |
| `0x0014274C` | 59,588 B (58.2 KiB) | `1.934` bits/B | 0 |
| `0x002A9F4C` | 59,520 B (58.1 KiB) | `4.015` bits/B | 0 |

- **Download Asset Map:** [`AWSE-r0-f8d9603ab28d4f9f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AWSE-r0-f8d9603ab28d4f9f.asset-map.json.gz) (37,115 B (36.2 KiB))

```sh
gzip -dk AWSE-r0-f8d9603ab28d4f9f.asset-map.json.gz && gbakit map verify rom.gba AWSE-r0-f8d9603ab28d4f9f.asset-map.json
gbakit assets export rom.gba --asset-map AWSE-r0-f8d9603ab28d4f9f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`11` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `7` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `2` `≥200`) · `2` relative `u32` TOCs · `262` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00a870`, `0x012f00`, `0x013034` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0002dc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x057fc2`, `0x089080`, `0x099dc6`, `0x2f476a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
