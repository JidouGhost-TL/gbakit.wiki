# Silent Scope

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AIPE-r0-256e139f304ded2e.html)** · **[Save Format Map](Silent-Scope-Save-map)**

- **Full Release Title:** Silent Scope (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `AIPE` / `AIP`
- **Release Key:** `AIPE-r0-256e139f304ded2e`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08659450)
- **Button Sequence:** `LEFT, START, START, DOWN, RIGHT, RIGHT, L, LEFT, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030050D8` · **ROM Table Address:** `0x08659450`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AIPE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AIPE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AIPE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Silent Scope Save Map](Silent-Scope-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/silent-scope/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 228,672 B (223.3 KiB) (2.73%) | 1,693 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 124,600 B (121.7 KiB) (1.49%) | 1 |
| **Unknown** | 8,035,336 B (7.66 MiB) (95.79%) | 1,574 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,268 |
| **Coverage %** | **4.21%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,859 / 3,268 (56.88%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,690 · 219,680 B (214.5 KiB)) · `rom.multiboot` (1 · 7,864 B (7.7 KiB)) · `audio.m4a-song-table` (1 · 936 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00752620` | 318,260 B (310.8 KiB) | `7.827` bits/B | 0 |
| `0x0065F118` | 217,592 B (212.5 KiB) | `7.157` bits/B | 8 |
| `0x00694330` | 199,508 B (194.8 KiB) | `6.980` bits/B | 0 |
| `0x0059FEB4` | 141,424 B (138.1 KiB) | `1.276` bits/B | 0 |
| `0x00450F0C` | 133,700 B (130.6 KiB) | `1.155` bits/B | 0 |

- **Download Asset Map:** [`AIPE-r0-256e139f304ded2e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AIPE-r0-256e139f304ded2e.asset-map.json.gz) (168,633 B (164.7 KiB))

```sh
gzip -dk AIPE-r0-256e139f304ded2e.asset-map.json.gz && gbakit map verify rom.gba AIPE-r0-256e139f304ded2e.asset-map.json
gbakit assets export rom.gba --asset-map AIPE-r0-256e139f304ded2e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,029` ASCII strings · `64` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `73` ROM pointer tables (`≥32` entries, `7` `≥200`) · `21` relative `u32` TOCs · `590` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x04afa8`, `0x04b010`, `0x04b03c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x04b570`, `0x04b718`, `0x04b77c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x056e42`, `0x699c0a`, `0x69a538`, `0x72615c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
