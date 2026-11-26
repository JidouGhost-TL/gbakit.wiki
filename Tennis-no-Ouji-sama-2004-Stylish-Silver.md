# Tennis no Ouji-sama 2004 - Stylish Silver

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4SJ-r0-dc8b8d42d2822073.html)** · **[Save Format Map](Tennis-no-Ouji-sama-2004-Stylish-Silver-Save-map)**

- **Full Release Title:** Tennis no Ouji-sama 2004 - Stylish Silver (Japan)
- **Game Code / Family:** `B4SJ` / `B4S`
- **Release Key:** `B4SJ-r0-dc8b8d42d2822073`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/B4SJ-r0-dc8b8d42d2822073-boot.png) ![Loaded](screenshots/B4SJ-r0-dc8b8d42d2822073-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x082ffc14)
- **Button Sequence:** `UP, UP, DOWN, DOWN, L, R, L, R, B, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x030004A7` · **ROM Table Address:** `0x082ffc14`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B4SJ
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tennis no Ouji-sama 2004 - Stylish Silver Save Map](Tennis-no-Ouji-sama-2004-Stylish-Silver-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tennis-no-ouji-sama-2004-stylish-silver/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `48` · RLE (`0x30`): `1` · Compressed Pointer Tables: `5` · SDK Save Tags: `SRAM_F_V103`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 16,027,652 B (15.29 MiB) (47.77%) | 3,462 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,696,730 B (1.62 MiB) (5.06%) | 1 |
| **Unknown** | 15,830,050 B (15.10 MiB) (47.18%) | 3,324 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 6,787 |
| **Coverage %** | **52.82%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,186 / 6,787 (46.94%) | — |

- **Top Identified Formats:** `audio.konami-sample` (820 · 14,719,223 B (14.04 MiB)) · `gfx.gba-palette` (2,593 · 897,536 B (876.5 KiB)) · `compress.bios-lz77` (48 · 410,701 B (401.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00FDECE8` | 441,504 B (431.2 KiB) | `6.259` bits/B | 0 |
| `0x00F7E914` | 61,620 B (60.2 KiB) | `1.755` bits/B | 0 |
| `0x00041634` | 59,864 B (58.5 KiB) | `6.084` bits/B | 0 |
| `0x0038B598` | 59,392 B (58.0 KiB) | `4.005` bits/B | 0 |
| `0x00021030` | 58,576 B (57.2 KiB) | `6.170` bits/B | 0 |

- **Download Asset Map:** [`B4SJ-r0-dc8b8d42d2822073.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B4SJ-r0-dc8b8d42d2822073.asset-map.json.gz) (395,353 B (386.1 KiB))

```sh
gzip -dk B4SJ-r0-dc8b8d42d2822073.asset-map.json.gz && gbakit map verify rom.gba B4SJ-r0-dc8b8d42d2822073.asset-map.json
gbakit assets export rom.gba --asset-map B4SJ-r0-dc8b8d42d2822073.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`40` ASCII strings · `169` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `64` ROM pointer tables (`≥32` entries, `7` `≥200`) · `21` relative `u32` TOCs · `326` OAM metasprite hits · FourCC archives: `KCEJ`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x504050` · `0x6ee080`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000668`, `0x0006e8`, `0x000714` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000bc0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0253f8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0xf9b1ec`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11e4fa`, `0x119933a`, `0x11cfefe`, `0x136f8f6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
