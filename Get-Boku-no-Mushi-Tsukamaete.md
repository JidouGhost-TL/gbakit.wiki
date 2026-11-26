# Get! - Boku no Mushi Tsukamaete

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BGBJ-r0-117dcbbe7b7f0f0d.html)**

- **Full Release Title:** Get! - Boku no Mushi Tsukamaete (Japan)
- **Game Code / Family:** `BGBJ` / `BGB`
- **Release Key:** `BGBJ-r0-117dcbbe7b7f0f0d`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BGBJ-r0-117dcbbe7b7f0f0d-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08106d40)
- **Button Sequence:** `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000F8D` · **ROM Table Address:** `0x08106d40`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BGBJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BGBJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BGBJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 127,088 B (124.1 KiB) (1.52%) | 1,247 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 793,972 B (775.4 KiB) (9.46%) | 1 |
| **Unknown** | 7,467,548 B (7.12 MiB) (89.02%) | 1,156 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,404 |
| **Coverage %** | **10.98%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,312 / 2,404 (54.58%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,245 · 126,240 B (123.3 KiB)) · `audio.m4a-song-table` (1 · 656 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005A0410` | 1,002,484 B (979.0 KiB) | `2.729` bits/B | 0 |
| `0x00156D00` | 524,608 B (512.3 KiB) | `3.256` bits/B | 1 |
| `0x004BF794` | 266,760 B (260.5 KiB) | `2.572` bits/B | 0 |
| `0x005009BC` | 237,868 B (232.3 KiB) | `2.826` bits/B | 0 |
| `0x0003AC70` | 220,564 B (215.4 KiB) | `6.769` bits/B | 1 |

- **Download Asset Map:** [`BGBJ-r0-117dcbbe7b7f0f0d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BGBJ-r0-117dcbbe7b7f0f0d.asset-map.json.gz) (151,182 B (147.6 KiB))

```sh
gzip -dk BGBJ-r0-117dcbbe7b7f0f0d.asset-map.json.gz && gbakit map verify rom.gba BGBJ-r0-117dcbbe7b7f0f0d.asset-map.json
gbakit assets export rom.gba --asset-map BGBJ-r0-117dcbbe7b7f0f0d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`22` ASCII strings · `16` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `7` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `85` ROM pointer tables (`≥32` entries, `10` `≥200`) · `2` relative `u32` TOCs · `649` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00c114`, `0x00d268`, `0x021898` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x021b5c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06f3a6`, `0x3ac588`, `0x3ac5ec`, `0x3ac5f0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
