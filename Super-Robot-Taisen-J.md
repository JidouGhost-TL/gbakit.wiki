# Super Robot Taisen J

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B6JJ-r0-a6d5e22f0e937865.html)**

- **Full Release Title:** Super Robot Taisen J (Japan)
- **Game Code / Family:** `B6JJ` / `B6J`
- **Release Key:** `B6JJ-r0-a6d5e22f0e937865`
- **Engine / SDK Community:** `comm-010`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B6JJ-r0-a6d5e22f0e937865-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08094ba8)
- **Button Sequence:** `START, RIGHT, LEFT, UP, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000012` · **ROM Table Address:** `0x08094ba8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B6JJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B6JJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B6JJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH512_V131`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,706,728 B (4.49 MiB) (28.05%) | 3,823 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 320,512 B (313.0 KiB) (1.91%) | 1 |
| **Unknown** | 11,749,976 B (11.21 MiB) (70.04%) | 2,591 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 6,415 |
| **Coverage %** | **29.96%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,255 / 6,415 (19.56%) | — |

- **Top Identified Formats:** `studio.plt-engine` (2,615 · 4,641,032 B (4.43 MiB)) · `gfx.gba-palette` (1,207 · 65,504 B (64.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00201DAC` | 1,258,904 B (1.20 MiB) | `6.417` bits/B | 0 |
| `0x004764A8` | 356,484 B (348.1 KiB) | `7.398` bits/B | 0 |
| `0x00E30928` | 260,824 B (254.7 KiB) | `7.407` bits/B | 0 |
| `0x000A9548` | 201,712 B (197.0 KiB) | `4.003` bits/B | 0 |
| `0x00854F34` | 161,884 B (158.1 KiB) | `6.959` bits/B | 0 |

- **Download Asset Map:** [`B6JJ-r0-a6d5e22f0e937865.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B6JJ-r0-a6d5e22f0e937865.asset-map.json.gz) (386,965 B (377.9 KiB))

```sh
gzip -dk B6JJ-r0-a6d5e22f0e937865.asset-map.json.gz && gbakit map verify rom.gba B6JJ-r0-a6d5e22f0e937865.asset-map.json
gbakit assets export rom.gba --asset-map B6JJ-r0-a6d5e22f0e937865.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`1` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `25` ROM pointer tables (`≥32` entries, `9` `≥200`) · `714` relative `u32` TOCs · `271` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x9d8b60`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2a1dec`, `0x2a8cc2`, `0x2ae77c`, `0x2b6458`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
