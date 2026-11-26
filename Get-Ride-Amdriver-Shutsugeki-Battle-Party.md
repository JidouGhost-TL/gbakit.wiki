# Get Ride! Amdriver - Shutsugeki! Battle Party

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BGPJ-r0-c16d7c1b85f2f309.html)**

- **Full Release Title:** Get Ride! Amdriver - Shutsugeki! Battle Party (Japan)
- **Game Code / Family:** `BGPJ` / `BGP`
- **Release Key:** `BGPJ-r0-c16d7c1b85f2f309`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BGPJ-r0-c16d7c1b85f2f309-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x08649318)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000260` · **ROM Table Address:** `0x08649318`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BGPJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BGPJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BGPJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `18` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 416,642 B (406.9 KiB) (2.48%) | 1,467 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 256 B (0.00%) | 1 |
| **Unknown** | 16,360,318 B (15.60 MiB) (97.52%) | 1,403 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,871 |
| **Coverage %** | **2.48%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,737 / 2,871 (60.50%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,448 · 300,736 B (293.7 KiB)) · `compress.bios-lz77` (17 · 108,394 B (105.9 KiB)) · `audio.m4a-song-table` (1 · 7,320 B (7.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00B21D1C` | 4,973,536 B (4.74 MiB) | `0.718` bits/B | 0 |
| `0x00820D8C` | 572,804 B (559.4 KiB) | `7.449` bits/B | 0 |
| `0x0079C8A8` | 447,380 B (436.9 KiB) | `6.694` bits/B | 0 |
| `0x0070BD30` | 334,076 B (326.2 KiB) | `7.342` bits/B | 0 |
| `0x008F253C` | 320,840 B (313.3 KiB) | `6.588` bits/B | 0 |

- **Download Asset Map:** [`BGPJ-r0-c16d7c1b85f2f309.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BGPJ-r0-c16d7c1b85f2f309.asset-map.json.gz) (164,129 B (160.3 KiB))

```sh
gzip -dk BGPJ-r0-c16d7c1b85f2f309.asset-map.json.gz && gbakit map verify rom.gba BGPJ-r0-c16d7c1b85f2f309.asset-map.json
gbakit assets export rom.gba --asset-map BGPJ-r0-c16d7c1b85f2f309.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`134` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `56` ROM pointer tables (`≥32` entries, `6` `≥200`) · `7` relative `u32` TOCs · `221` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0025cc`, `0x002658`, `0x002688` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0029fc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x201852`, `0x71423e`, `0x723572`, `0x796ac0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
