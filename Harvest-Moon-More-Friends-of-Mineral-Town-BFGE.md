# Harvest Moon - More Friends of Mineral Town

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFGE-r0-e754155f92b4809d.html)** · **[Save Format Map](Harvest-Moon-More-Friends-of-Mineral-Town-BFGE-Save-map)**

- **Full Release Title:** Harvest Moon - More Friends of Mineral Town (USA)
- **Game Code / Family:** `BFGE` / `BFG`
- **Release Key:** `BFGE-r0-e754155f92b4809d`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BFGE-r0-e754155f92b4809d-boot.png) ![Loaded](screenshots/BFGE-r0-e754155f92b4809d-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0810b7b0)
- **Button Sequence:** `A, A, DOWN, B, R, A, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000404` · **ROM Table Address:** `0x0810b7b0`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BFGE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BFGE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BFGE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Harvest Moon - More Friends of Mineral Town Save Map](Harvest-Moon-More-Friends-of-Mineral-Town-BFGE-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/harvest-moon-more-friends-of-mineral-town-bfge/harvest-moon-more-friends-of-mineral-town-bfge.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/harvest-moon-more-friends-of-mineral-town-bfge/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,901,104 B (2.77 MiB) (17.29%) | 2,497 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 6,448,952 B (6.15 MiB) (38.44%) | 1 |
| **Unknown** | 7,427,160 B (7.08 MiB) (44.27%) | 1,793 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,291 |
| **Coverage %** | **55.73%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,539 / 4,291 (59.17%) | — |

- **Top Identified Formats:** `studio.riff-scr` (1,415 · 2,790,264 B (2.66 MiB)) · `gfx.gba-palette` (1,080 · 108,960 B (106.4 KiB)) · `audio.m4a-song-table` (1 · 1,688 B (1.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0014568C` | 6,012,936 B (5.73 MiB) | `6.972` bits/B | 8 |
| `0x009AB014` | 190,644 B (186.2 KiB) | `5.787` bits/B | 1 |
| `0x0011CA5C` | 165,272 B (161.4 KiB) | `3.567` bits/B | 0 |
| `0x000D0020` | 67,812 B (66.2 KiB) | `6.721` bits/B | 0 |
| `0x00081100` | 64,588 B (63.1 KiB) | `6.724` bits/B | 0 |

- **Download Asset Map:** [`BFGE-r0-e754155f92b4809d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BFGE-r0-e754155f92b4809d.asset-map.json.gz) (221,247 B (216.1 KiB))

```sh
gzip -dk BFGE-r0-e754155f92b4809d.asset-map.json.gz && gbakit map verify rom.gba BFGE-r0-e754155f92b4809d.asset-map.json
gbakit assets export rom.gba --asset-map BFGE-r0-e754155f92b4809d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`30,517` ASCII strings · `109` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `4` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `125` ROM pointer tables (`≥32` entries, `9` `≥200`) · `124` relative `u32` TOCs · `101` OAM metasprite hits · FourCC archives: `RIFF`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x97408e` · `0x974aca`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0d839c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0d83a4`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0d8668`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0d8524`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0d85e8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0d83a8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0d8418`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x351c88`, `0x651704`, `0x656914`, `0x65d098`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
