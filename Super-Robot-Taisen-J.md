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
| **Identified** | 72,576 B (70.9 KiB) (0.43%) | 1,273 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 320,512 B (313.0 KiB) (1.91%) | 1 |
| **Unknown** | 16,384,128 B (15.63 MiB) (97.66%) | 1,188 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,462 |
| **Coverage %** | **2.34%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,318 / 2,462 (53.53%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,272 · 72,384 B (70.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001E7A00` | 1,366,340 B (1.30 MiB) | `6.473` bits/B | 0 |
| `0x00450484` | 565,056 B (551.8 KiB) | `7.396` bits/B | 0 |
| `0x006646D0` | 440,624 B (430.3 KiB) | `6.741` bits/B | 0 |
| `0x00C6E304` | 377,340 B (368.5 KiB) | `7.262` bits/B | 0 |
| `0x0099F3B8` | 330,824 B (323.1 KiB) | `6.806` bits/B | 0 |

- **Download Asset Map:** [`B6JJ-r0-a6d5e22f0e937865.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B6JJ-r0-a6d5e22f0e937865.asset-map.json.gz) (145,558 B (142.1 KiB))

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
