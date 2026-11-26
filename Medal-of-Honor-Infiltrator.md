# Medal of Honor - Infiltrator

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMHE-r0-cb2afd12e286890f.html)**

- **Full Release Title:** Medal of Honor - Infiltrator (USA, Europe) (En,Fr,De)
- **Game Code / Family:** `BMHE` / `BMH`
- **Release Key:** `BMHE-r0-cb2afd12e286890f`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BMHE-r0-cb2afd12e286890f-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Max Ammo / Full Health Replenishment
- **Button Sequence:** `RIGHT, RIGHT, START, START, A, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02008000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Sound chime and ammunition / health gauges replenished to maximum

```sh
gbakit cheat verify BMHE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BMHE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BMHE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,374,289 B (4.17 MiB) (26.07%) | 743 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,019,888 B (996.0 KiB) (6.08%) | 1 |
| **Unknown** | 11,383,039 B (10.86 MiB) (67.85%) | 522 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 1,266 |
| **Coverage %** | **32.15%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 645 / 1,266 (50.95%) | — |

- **Top Identified Formats:** `video.mobiclip-v1` (15 · 2,925,360 B (2.79 MiB)) · `audio.logik-sample` (123 · 1,345,889 B (1.28 MiB)) · `gfx.gba-palette` (604 · 102,848 B (100.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00BD8338` | 3,337,432 B (3.18 MiB) | `6.895` bits/B | 0 |
| `0x004806E4` | 461,504 B (450.7 KiB) | `3.808` bits/B | 0 |
| `0x0016594C` | 371,180 B (362.5 KiB) | `6.672` bits/B | 0 |
| `0x006FD064` | 206,080 B (201.2 KiB) | `3.932` bits/B | 0 |
| `0x007945C4` | 203,296 B (198.5 KiB) | `2.440` bits/B | 0 |

- **Download Asset Map:** [`BMHE-r0-cb2afd12e286890f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BMHE-r0-cb2afd12e286890f.asset-map.json.gz) (77,554 B (75.7 KiB))

```sh
gzip -dk BMHE-r0-cb2afd12e286890f.asset-map.json.gz && gbakit map verify rom.gba BMHE-r0-cb2afd12e286890f.asset-map.json
gbakit assets export rom.gba --asset-map BMHE-r0-cb2afd12e286890f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`477` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `26` · LZ77 `0x11/12`: `29` · Huffman `0x13`: `12` · RLE `0x14/15`: `30`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `2` `≥200`) · `227` relative `u32` TOCs · `225` OAM metasprite hits · FourCC archives: `GBAMOD30`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x1ef2c0`, `0x1ef950`, `0x1ef964` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x1ef3fc`, `0xab2a94`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1ec368`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1ec3b0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1ec27c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1ec36c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x1ec07c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x1ec094`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x1ec058`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x1ec370`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x079dc0`, `0x08b2ba`, `0x120b26`, `0x124a0a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
