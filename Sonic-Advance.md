# Sonic Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASOE-r0-afc29e3325baf68a.html)**

- **Full Release Title:** Sonic Advance (USA) (En,Ja)
- **Game Code / Family:** `ASOE` / `ASO`
- **Release Key:** `ASOE-r0-afc29e3325baf68a`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/ASOE-r0-afc29e3325baf68a-boot.png) ![Loaded](screenshots/ASOE-r0-afc29e3325baf68a-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Tiny Chao Garden Bonus Combo (999 rings)
- **Button Sequence:** `UP, RIGHT, DOWN, LEFT, RIGHT, UP, LEFT, DOWN`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Ring pickup chime and 999 bonus rings added to Tiny Chao Garden

```sh
gbakit cheat verify ASNE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ASNE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ASNE_reaction.png) |

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Deep In-Game Late-Stage Warp Save:** [asoe_deep.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/asoe_deep.sav) (`Flash 512K (64 KiB)`, `sum32_le (0x042C over [0x0000..0x042C))`, `persisted_clean=True`, `93.71%` visual diff)
  - **Reached State:** All 7 Chaos Emeralds + Extra Zone unlocked -> LIVE Super Sonic gameplay on The Moon Zone (Earth visible in starry sky, 43 rings)
- **Hidden / Post-Game Unlock Save:** [asoe_unlocked.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/asoe_unlocked.sav) (`Flash 512K (64 KiB)`, `sum32_le`, `persisted_clean=True`)
  - **Unlocked Modes:** Full Stage Select Menu (Zone 1 Act 1 through X-Zone & The Moon Zone), All 7 Chaos Emeralds (Super Sonic / Extra Zone unlocked), All 4 Characters Cleared

| Baseline (Fresh Save) | Deep In-Game Warp |
| :---: | :---: |
| ![ASOE Baseline (Fresh Save)](images/late-game-saves/asoe_baseline.png) | ![ASOE Deep In-Game Warp](images/late-game-saves/asoe_ingame.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `14` · RLE (`0x30`): `57` · Compressed Pointer Tables: `3` · SDK Save Tags: `FLASH_V126`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 446,817 B (436.3 KiB) (5.33%) | 634 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 28,825 B (28.1 KiB) (0.34%) | 1 |
| **Unknown** | 7,912,966 B (7.55 MiB) (94.33%) | 607 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,242 |
| **Coverage %** | **5.67%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 708 / 1,242 (57.00%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (9 · 286,320 B (279.6 KiB)) · `gfx.gba-palette` (551 · 106,912 B (104.4 KiB)) · `compress.bios-rle` (72 · 50,929 B (49.7 KiB)) · `audio.m4a-song-table` (1 · 2,464 B (2.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00322020` | 910,064 B (888.7 KiB) | `4.756` bits/B | 0 |
| `0x00180EE4` | 718,284 B (701.4 KiB) | `2.670` bits/B | 0 |
| `0x00283F98` | 647,272 B (632.1 KiB) | `2.864` bits/B | 0 |
| `0x00766694` | 276,276 B (269.8 KiB) | `7.409` bits/B | 0 |
| `0x00242444` | 269,108 B (262.8 KiB) | `2.275` bits/B | 0 |

- **Download Asset Map:** [`ASOE-r0-afc29e3325baf68a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ASOE-r0-afc29e3325baf68a.asset-map.json.gz) (71,813 B (70.1 KiB))

```sh
gzip -dk ASOE-r0-afc29e3325baf68a.asset-map.json.gz && gbakit map verify rom.gba ASOE-r0-afc29e3325baf68a.asset-map.json
gbakit assets export rom.gba --asset-map ASOE-r0-afc29e3325baf68a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`30` ASCII strings · `8` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `4` `≥200`) · `2` relative `u32` TOCs · `502` OAM metasprite hits

### Verified ROM Offsets & Notes (Dimps / Sega · Platformer)

- **Verified Text Encoding:** Tile-graphic UI + minimal ASCII zone labels (0x682944)
- **Level Pointer Table:** `0x0B7F4C` (72 entries)
- **Sample ASCII HUD Offset:** `0x682944`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006d74`, `0x007100`, `0x007180` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00727c`, `0x0072e0`, `0x007350`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0997f6`, `0x41c62e`, `0x4a6a48`, `0x57fe8a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
