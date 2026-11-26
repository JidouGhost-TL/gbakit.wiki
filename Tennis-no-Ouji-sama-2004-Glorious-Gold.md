# Tennis no Ouji-sama 2004 - Glorious Gold

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4GJ-r0-ebe027f621b219cf.html)** · **[Save Format Map](Tennis-no-Ouji-sama-2004-Glorious-Gold-Save-map)**

- **Full Release Title:** Tennis no Ouji-sama 2004 - Glorious Gold (Japan)
- **Game Code / Family:** `B4GJ` / `B4G`
- **Release Key:** `B4GJ-r0-ebe027f621b219cf`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/B4GJ-r0-ebe027f621b219cf-boot.png) ![Loaded](screenshots/B4GJ-r0-ebe027f621b219cf-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x083035d8)
- **Button Sequence:** `UP, UP, DOWN, DOWN, L, R, L, R, B, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x030004A7` · **ROM Table Address:** `0x083035d8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B4GJ
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tennis no Ouji-sama 2004 - Glorious Gold Save Map](Tennis-no-Ouji-sama-2004-Glorious-Gold-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tennis-no-ouji-sama-2004-glorious-gold/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `48` · RLE (`0x30`): `0` · Compressed Pointer Tables: `5` · SDK Save Tags: `SRAM_F_V103`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 16,038,708 B (15.30 MiB) (47.80%) | 3,436 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,679,386 B (1.60 MiB) (5.00%) | 1 |
| **Unknown** | 15,836,338 B (15.10 MiB) (47.20%) | 3,286 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 6,723 |
| **Coverage %** | **52.80%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,139 / 6,723 (46.69%) | — |

- **Top Identified Formats:** `audio.konami-sample` (820 · 14,719,223 B (14.04 MiB)) · `gfx.gba-palette` (2,566 · 886,112 B (865.3 KiB)) · `compress.bios-lz77` (48 · 424,100 B (414.2 KiB)) · `compress.bios-rle` (1 · 9,081 B (8.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00FE05FC` | 452,428 B (441.8 KiB) | `6.258` bits/B | 1 |
| `0x00051B3C` | 122,316 B (119.4 KiB) | `6.098` bits/B | 0 |
| `0x00030C38` | 64,972 B (63.4 KiB) | `6.139` bits/B | 0 |
| `0x00041128` | 63,012 B (61.5 KiB) | `6.089` bits/B | 0 |
| `0x00020820` | 60,624 B (59.2 KiB) | `6.174` bits/B | 0 |

- **Download Asset Map:** [`B4GJ-r0-ebe027f621b219cf.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B4GJ-r0-ebe027f621b219cf.asset-map.json.gz) (391,314 B (382.1 KiB))

```sh
gzip -dk B4GJ-r0-ebe027f621b219cf.asset-map.json.gz && gbakit map verify rom.gba B4GJ-r0-ebe027f621b219cf.asset-map.json
gbakit assets export rom.gba --asset-map B4GJ-r0-ebe027f621b219cf.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`40` ASCII strings · `169` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `64` ROM pointer tables (`≥32` entries, `7` `≥200`) · `21` relative `u32` TOCs · `329` OAM metasprite hits · FourCC archives: `KCEJ`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x508414` · `0x6f2444`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000668`, `0x0006e8`, `0x000714` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000bc0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0253d8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0xf9f5ac`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x119d6fa`, `0x11d42be`, `0x1373cb6`, `0x13a87b6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
