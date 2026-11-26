# Mario & Luigi - Superstar Saga

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A88E-r0-af9066e7eacdab91.html)** · **[Save Format Map](Mario-and-Luigi-Superstar-Saga-Save-map)**

- **Full Release Title:** Mario & Luigi - Superstar Saga (USA)
- **Game Code / Family:** `A88E` / `A88`
- **Release Key:** `A88E-r0-af9066e7eacdab91`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Extra Mini-Game & Sound Player Unlock
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02001400`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Sound chime and extra mini-game / sound player unlocked in RAM & VRAM

```sh
gbakit cheat verify A88E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A88E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A88E_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mario & Luigi - Superstar Saga Save Map](Mario-and-Luigi-Superstar-Saga-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/mario-and-luigi-superstar-saga/mario-and-luigi-superstar-saga.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mario-and-luigi-superstar-saga/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `4` · **Caller Chains:** `3` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 134,906 B (131.7 KiB) (0.80%) | 1,193 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 133,316 B (130.2 KiB) (0.79%) | 1 |
| **Unknown** | 16,508,994 B (15.74 MiB) (98.40%) | 1,076 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,270 |
| **Coverage %** | **1.60%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,258 / 2,270 (55.42%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,189 · 111,008 B (108.4 KiB)) · `rom.multiboot` (1 · 20,896 B (20.4 KiB)) · `audio.m4a-song-table` (1 · 2,584 B (2.5 KiB)) · `studio.is-asc03` (1 · 226 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003A713E` | 12,354,698 B (11.78 MiB) | `5.742` bits/B | 0 |
| `0x0021B010` | 1,622,092 B (1.55 MiB) | `5.958` bits/B | 0 |
| `0x00F74768` | 267,836 B (261.6 KiB) | `6.806` bits/B | 4 |
| `0x00FB67BC` | 167,808 B (163.9 KiB) | `7.014` bits/B | 8 |
| `0x0017131C` | 160,232 B (156.5 KiB) | `6.424` bits/B | 0 |

- **Download Asset Map:** [`A88E-r0-af9066e7eacdab91.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A88E-r0-af9066e7eacdab91.asset-map.json.gz) (138,098 B (134.9 KiB))

```sh
gzip -dk A88E-r0-af9066e7eacdab91.asset-map.json.gz && gbakit map verify rom.gba A88E-r0-af9066e7eacdab91.asset-map.json
gbakit assets export rom.gba --asset-map A88E-r0-af9066e7eacdab91.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`21,988` ASCII strings · `7` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `66` ROM pointer tables (`≥32` entries, `25` `≥200`) · `84` relative `u32` TOCs · `241` OAM metasprite hits

### Verified ROM Offsets & Notes (AlphaDream / Nintendo · RPG)

- **Verified Text Encoding:** Plain ASCII null-terminated strings in categorized ROM pointer tables
- **Item String Table:** `0x3BBF5C` (707 entries)
- **Sample String Offset:** `0x3bbdbc`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x1e263c` · `0x1e27bc`

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x01a834` · official 18 KB GBP logo @ `0x1dd7f4`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x019e20`, `0x019f08`, `0x019f58` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01a78c`, `0x01a800`, `0x01a874`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x123ec8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x124360`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x34af88`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x66cad4`, `0xf6f326`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
