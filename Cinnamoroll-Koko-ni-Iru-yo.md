# Cinnamoroll - Koko ni Iru yo

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPSJ-r0-9a677452e232f7e8.html)**

- **Full Release Title:** Cinnamoroll - Koko ni Iru yo (Japan)
- **Game Code / Family:** `BPSJ` / `BPS`
- **Release Key:** `BPSJ-r0-9a677452e232f7e8`
- **Engine / SDK Community:** `comm-010`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BPSJ-r0-9a677452e232f7e8-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080b12d4)
- **Button Sequence:** `START, RIGHT, LEFT, UP, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000078` · **ROM Table Address:** `0x080b12d4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BPSJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BPSJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BPSJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 151,194 B (147.7 KiB) (3.60%) | 562 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 430,136 B (420.1 KiB) (10.26%) | 1 |
| **Unknown** | 3,612,974 B (3.45 MiB) (86.14%) | 474 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,037 |
| **Coverage %** | **13.86%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 89 / 1,037 (8.58%) | — |

- **Top Identified Formats:** `studio.plt-engine` (477 · 132,338 B (129.2 KiB)) · `gfx.gba-palette` (82 · 11,744 B (11.5 KiB)) · `rom.multiboot` (1 · 6,208 B (6.1 KiB)) · `audio.m4a-song-table` (1 · 712 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00030C7C` | 414,400 B (404.7 KiB) | `6.575` bits/B | 0 |
| `0x000F254C` | 324,292 B (316.7 KiB) | `7.627` bits/B | 0 |
| `0x00141830` | 105,252 B (102.8 KiB) | `7.632` bits/B | 0 |
| `0x000149E4` | 69,412 B (67.8 KiB) | `6.510` bits/B | 0 |
| `0x000D1210` | 63,348 B (61.9 KiB) | `3.363` bits/B | 0 |

- **Download Asset Map:** [`BPSJ-r0-9a677452e232f7e8.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BPSJ-r0-9a677452e232f7e8.asset-map.json.gz) (48,176 B (47.0 KiB))

```sh
gzip -dk BPSJ-r0-9a677452e232f7e8.asset-map.json.gz && gbakit map verify rom.gba BPSJ-r0-9a677452e232f7e8.asset-map.json
gbakit assets export rom.gba --asset-map BPSJ-r0-9a677452e232f7e8.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`18` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `7` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `0` `≥200`) · `16` relative `u32` TOCs · `520` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0072c8`, `0x007324`, `0x0076f0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0073e4`, `0x007448`, `0x0074b4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00864c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x008694`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0085cc`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x008650`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x00838c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0083a8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x00836c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x008654`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x025b66`, `0x054b76`, `0x09ecc8`, `0x15638a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
