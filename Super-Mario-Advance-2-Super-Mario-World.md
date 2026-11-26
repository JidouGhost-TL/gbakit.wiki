# Super Mario Advance 2 - Super Mario World

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AA2E-r0-63d9fff04c635990.html)** · **[Save Format Map](Super-Mario-Advance-2-Super-Mario-World-Save-map)**

- **Full Release Title:** Super Mario Advance 2 - Super Mario World (USA, Australia)
- **Game Code / Family:** `AA2E` / `AA2`
- **Release Key:** `AA2E-r0-63d9fff04c635990`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080d45d0)
- **Button Sequence:** `RIGHT, SELECT, LEFT, L, R, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002F88` · **ROM Table Address:** `0x080d45d0`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AA2E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AA2E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AA2E_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Mario Advance 2 - Super Mario World Save Map](Super-Mario-Advance-2-Super-Mario-World-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-mario-advance-2-super-mario-world/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Deep In-Game Late-Stage Warp Save:** [aa2e_deep.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/aa2e_deep.sav) (`EEPROM 64K (8 KiB)`, `sum16_le_over_rev8_logical_slot (0x0104 + 0x0284)`, `persisted_clean=True`, `25.07%` visual diff)
  - **Reached State:** 96-exit Post-Game EXTRA mode unlocked -> LIVE Autumn/Fall-palette Dinosaur Land overworld with all paths unlocked
- **Hidden / Post-Game Unlock Save:** [aa2e_unlocked.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/aa2e_unlocked.sav) (`EEPROM 64K (8 KiB)` · `eeprom_rev8`, `sum16_le_over_rev8_logical_slot`, `persisted_clean=True`)
  - **Unlocked Modes:** Hidden Post-Game EXTRA Mode (Special World / Fall Palette), Choose a File: `File A ... EXTRA - WORLD 1` golden italic badge

| Baseline (Fresh Save) | Deep In-Game Warp |
| :---: | :---: |
| ![AA2E Baseline (Fresh Save)](images/late-game-saves/aa2e_baseline.png) | ![AA2E Deep In-Game Warp](images/late-game-saves/aa2e_ingame.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `4` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 986,032 B (962.9 KiB) (23.51%) | 797 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,046,928 B (1022.4 KiB) (24.96%) | 1 |
| **Unknown** | 2,161,344 B (2.06 MiB) (51.53%) | 761 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,559 |
| **Coverage %** | **48.47%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 752 / 1,559 (48.24%) | — |

- **Top Identified Formats:** `audio.ead-sma-sample` (88 · 806,720 B (787.8 KiB)) · `gfx.gba-palette` (696 · 85,152 B (83.2 KiB)) · `compress.bios-huffman` (7 · 52,616 B (51.4 KiB)) · `rom.multiboot` (1 · 35,972 B (35.1 KiB)) · `compress.bios-lz77` (4 · 5,380 B (5.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002DF247` | 136,233 B (133.0 KiB) | `5.723` bits/B | 0 |
| `0x0000F91C` | 133,352 B (130.2 KiB) | `6.375` bits/B | 0 |
| `0x0010B13C` | 131,072 B (128.0 KiB) | `5.317` bits/B | 8 |
| `0x00030224` | 127,928 B (124.9 KiB) | `6.355` bits/B | 0 |
| `0x00051644` | 127,168 B (124.2 KiB) | `6.305` bits/B | 0 |

- **Download Asset Map:** [`AA2E-r0-63d9fff04c635990.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AA2E-r0-63d9fff04c635990.asset-map.json.gz) (103,714 B (101.3 KiB))

```sh
gzip -dk AA2E-r0-63d9fff04c635990.asset-map.json.gz && gbakit map verify rom.gba AA2E-r0-63d9fff04c635990.asset-map.json
gbakit assets export rom.gba --asset-map AA2E-r0-63d9fff04c635990.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`57` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `2` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `5` `≥200`) · `8` relative `u32` TOCs · `320` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x07e5d8`, `0x07e7d8`, `0x07e7f4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x07e714`, `0x07e98c`, `0x07ec30`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x09dfda`, `0x0e3fc4`, `0x2881d6`, `0x29b2e2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
