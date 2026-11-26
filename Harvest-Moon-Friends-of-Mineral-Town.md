# Harvest Moon - Friends of Mineral Town

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A4NE-r0-ca6cebe7211b6f26.html)** · **[Save Format Map](Harvest-Moon-Friends-of-Mineral-Town-Save-map)**

- **Full Release Title:** Harvest Moon - Friends of Mineral Town (USA)
- **Game Code / Family:** `A4NE` / `A4N`
- **Release Key:** `A4NE-r0-ca6cebe7211b6f26`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08102ad8)
- **Button Sequence:** `A, A, DOWN, B, R, A, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000404` · **ROM Table Address:** `0x08102ad8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A4NE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A4NE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A4NE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Harvest Moon - Friends of Mineral Town Save Map](Harvest-Moon-Friends-of-Mineral-Town-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/harvest-moon-friends-of-mineral-town/harvest-moon-friends-of-mineral-town.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/harvest-moon-friends-of-mineral-town/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `4` · **Caller Chains:** `3` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,522,037 B (2.41 MiB) (30.07%) | 2,378 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 671,164 B (655.4 KiB) (8.00%) | 1 |
| **Unknown** | 5,195,407 B (4.95 MiB) (61.93%) | 1,843 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,222 |
| **Coverage %** | **38.07%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,424 / 4,222 (57.41%) | — |

- **Top Identified Formats:** `studio.riff-scr` (1,328 · 2,410,853 B (2.30 MiB)) · `gfx.gba-palette` (1,047 · 100,224 B (97.9 KiB)) · `compress.bios-rle` (1 · 9,080 B (8.9 KiB)) · `audio.m4a-song-table` (1 · 1,688 B (1.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004F90CC` | 2,503,032 B (2.39 MiB) | `6.211` bits/B | 1 |
| `0x0013B288` | 1,510,952 B (1.44 MiB) | `6.674` bits/B | 8 |
| `0x0011031C` | 174,292 B (170.2 KiB) | `3.777` bits/B | 0 |
| `0x0005447C` | 143,568 B (140.2 KiB) | `6.820` bits/B | 0 |
| `0x000D3684` | 52,932 B (51.7 KiB) | `6.618` bits/B | 0 |

- **Download Asset Map:** [`A4NE-r0-ca6cebe7211b6f26.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A4NE-r0-ca6cebe7211b6f26.asset-map.json.gz) (211,618 B (206.7 KiB))

```sh
gzip -dk A4NE-r0-ca6cebe7211b6f26.asset-map.json.gz && gbakit map verify rom.gba A4NE-r0-ca6cebe7211b6f26.asset-map.json
gbakit assets export rom.gba --asset-map A4NE-r0-ca6cebe7211b6f26.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`29,521` ASCII strings · `77` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `4` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `119` ROM pointer tables (`≥32` entries, `7` `≥200`) · `79` relative `u32` TOCs · `220` OAM metasprite hits · FourCC archives: `RIFF`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0d077c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0d0784`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0d0a48`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0d0904`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0d09c8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0d0788`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0d07f8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x6b0c80`, `0x6b5e90`, `0x6bc614`, `0x758a1a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
