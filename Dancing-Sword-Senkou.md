# Dancing Sword - Senkou

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A9SJ-r0-5c1ea6157bab4eea.html)** · **[Save Format Map](Dancing-Sword-Senkou-Save-map)**

- **Full Release Title:** Dancing Sword - Senkou (Japan)
- **Game Code / Family:** `A9SJ` / `A9S`
- **Release Key:** `A9SJ-r0-5c1ea6157bab4eea`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A9SJ-r0-5c1ea6157bab4eea-boot.png) ![Loaded](screenshots/A9SJ-r0-5c1ea6157bab4eea-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0879acfc)
- **Button Sequence:** `START, RIGHT, LEFT, UP, RIGHT, LEFT, LEFT, UP, START, START, RIGHT, LEFT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x030003C1` · **ROM Table Address:** `0x0879acfc`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A9SJ
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dancing Sword - Senkou Save Map](Dancing-Sword-Senkou-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dancing-sword-senkou/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 217,912 B (212.8 KiB) (2.60%) | 864 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 274,124 B (267.7 KiB) (3.27%) | 1 |
| **Unknown** | 7,896,572 B (7.53 MiB) (94.13%) | 769 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,634 |
| **Coverage %** | **5.87%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 936 / 1,634 (57.28%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (862 · 216,704 B (211.6 KiB)) · `audio.m4a-song-table` (1 · 1,016 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0068BE7C` | 322,160 B (314.6 KiB) | `7.038` bits/B | 0 |
| `0x0071A67C` | 238,656 B (233.1 KiB) | `6.745` bits/B | 0 |
| `0x00005BC4` | 170,812 B (166.8 KiB) | `6.412` bits/B | 0 |
| `0x001510E4` | 135,228 B (132.1 KiB) | `4.070` bits/B | 0 |
| `0x006DFA20` | 134,380 B (131.2 KiB) | `5.982` bits/B | 0 |

- **Download Asset Map:** [`A9SJ-r0-5c1ea6157bab4eea.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A9SJ-r0-5c1ea6157bab4eea.asset-map.json.gz) (104,839 B (102.4 KiB))

```sh
gzip -dk A9SJ-r0-5c1ea6157bab4eea.asset-map.json.gz && gbakit map verify rom.gba A9SJ-r0-5c1ea6157bab4eea.asset-map.json
gbakit assets export rom.gba --asset-map A9SJ-r0-5c1ea6157bab4eea.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`11` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `17` ROM pointer tables (`≥32` entries, `3` `≥200`) · `2` relative `u32` TOCs · `255` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x26bd3c`, `0x46e18e`, `0x69335c`, `0x704592`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
