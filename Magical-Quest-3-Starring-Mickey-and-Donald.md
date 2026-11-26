# Magical Quest 3 Starring Mickey & Donald

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMQE-r0-28ce9d2e800b54c0.html)** · **[Save Format Map](Magical-Quest-3-Starring-Mickey-and-Donald-Save-map)**

- **Full Release Title:** Magical Quest 3 Starring Mickey & Donald (USA) (En,Fr,De)
- **Game Code / Family:** `BMQE` / `BMQ`
- **Release Key:** `BMQE-r0-28ce9d2e800b54c0`
- **Engine / SDK Community:** `comm-040`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BMQE-r0-28ce9d2e800b54c0-boot.png) ![Loaded](screenshots/BMQE-r0-28ce9d2e800b54c0-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x081194bc)
- **Button Sequence:** `DOWN, A, B, SELECT, START, RIGHT, LEFT, UP, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030009B8` · **ROM Table Address:** `0x081194bc`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BMQE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BMQE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BMQE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Magical Quest 3 Starring Mickey & Donald Save Map](Magical-Quest-3-Starring-Mickey-and-Donald-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/magical-quest-3-starring-mickey-and-donald/magical-quest-3-starring-mickey-and-donald.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/magical-quest-3-starring-mickey-and-donald/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `614` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 201,396 B (196.7 KiB) (2.40%) | 1,401 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 4,061,168 B (3.87 MiB) (48.41%) | 1 |
| **Unknown** | 4,126,044 B (3.93 MiB) (49.19%) | 1,334 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,736 |
| **Coverage %** | **50.81%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,549 / 2,736 (56.62%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (56 · 117,818 B (115.1 KiB)) · `gfx.gba-palette` (1,342 · 79,424 B (77.6 KiB)) · `compress.bios-rle` (1 · 2,330 B (2.3 KiB)) · `audio.m4a-song-table` (1 · 1,632 B (1.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0012347C` | 365,800 B (357.2 KiB) | `6.976` bits/B | 8 |
| `0x001D7500` | 289,376 B (282.6 KiB) | `6.424` bits/B | 0 |
| `0x00379F14` | 204,820 B (200.0 KiB) | `5.242` bits/B | 0 |
| `0x0032E00A` | 194,294 B (189.7 KiB) | `4.963` bits/B | 0 |
| `0x002D2920` | 186,144 B (181.8 KiB) | `6.947` bits/B | 0 |

- **Download Asset Map:** [`BMQE-r0-28ce9d2e800b54c0.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BMQE-r0-28ce9d2e800b54c0.asset-map.json.gz) (157,420 B (153.7 KiB))

```sh
gzip -dk BMQE-r0-28ce9d2e800b54c0.asset-map.json.gz && gbakit map verify rom.gba BMQE-r0-28ce9d2e800b54c0.asset-map.json
gbakit assets export rom.gba --asset-map BMQE-r0-28ce9d2e800b54c0.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `5` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `240` ROM pointer tables (`≥32` entries, `24` `≥200`) · `1` relative `u32` TOCs · `59` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x014d98`, `0x014e84`, `0x0152a4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0165c0`, `0x23b6c8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x23b6c4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x2c4154`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x17f6d0`, `0x1ce4a8`, `0x1ced8c`, `0x29a3f2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
