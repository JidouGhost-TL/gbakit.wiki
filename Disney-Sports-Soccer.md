# Disney Sports - Soccer

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A6DE-r0-cb7ee4c90be3dd79.html)**

- **Full Release Title:** Disney Sports - Soccer (USA)
- **Game Code / Family:** `A6DE` / `A6D`
- **Release Key:** `A6DE-r0-cb7ee4c90be3dd79`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A6DE-r0-cb7ee4c90be3dd79-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Secret All-Star Tournament Mode & Team Unlock
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02002000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Sound chime and secret tournament mode unlocked in VRAM & EWRAM

```sh
gbakit cheat verify A6DE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A6DE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A6DE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `7596` · Compressed Pointer Tables: `50` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 85,856 B (83.8 KiB) (0.51%) | 1,763 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,618,384 B (1.54 MiB) (9.65%) | 1 |
| **Unknown** | 15,072,976 B (14.37 MiB) (89.84%) | 1,533 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,297 |
| **Coverage %** | **10.16%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,964 / 3,297 (59.57%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,762 · 85,664 B (83.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0010B0DC` | 14,064,980 B (13.41 MiB) | `6.981` bits/B | 1 |
| `0x00060828` | 92,784 B (90.6 KiB) | `6.527` bits/B | 0 |
| `0x00020518` | 67,076 B (65.5 KiB) | `6.588` bits/B | 0 |
| `0x00051FFC` | 50,612 B (49.4 KiB) | `6.553` bits/B | 0 |
| `0x00013888` | 42,316 B (41.3 KiB) | `6.565` bits/B | 0 |

- **Download Asset Map:** [`A6DE-r0-cb7ee4c90be3dd79.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A6DE-r0-cb7ee4c90be3dd79.asset-map.json.gz) (172,467 B (168.4 KiB))

```sh
gzip -dk A6DE-r0-cb7ee4c90be3dd79.asset-map.json.gz && gbakit map verify rom.gba A6DE-r0-cb7ee4c90be3dd79.asset-map.json
gbakit assets export rom.gba --asset-map A6DE-r0-cb7ee4c90be3dd79.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `112` ROM pointer tables (`≥32` entries, `7` `≥200`) · `33` relative `u32` TOCs · `121` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000350`, `0x0e4d60`, `0x0e4da0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0e7b38`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00a6e4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00aaf8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x00a8c0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x00aafc`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x00a6e0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x00a71c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x009ea4`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x00a6dc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x83c5c6`, `0x8c89b8`, `0xdbc8f8`, `0xdd0f40`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
