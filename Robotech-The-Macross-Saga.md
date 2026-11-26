# Robotech - The Macross Saga

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ARBE-r0-07e2ac34326977a7.html)**

- **Full Release Title:** Robotech - The Macross Saga (USA, Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `ARBE` / `ARB`
- **Release Key:** `ARBE-r0-07e2ac34326977a7`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ARBE-r0-07e2ac34326977a7-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08439218)
- **Button Sequence:** `DOWN, A, SELECT, B, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03007E98` · **ROM Table Address:** `0x08439218`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ARBE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ARBE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ARBE_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 162,880 B (159.1 KiB) (1.94%) | 1,125 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 853,174 B (833.2 KiB) (10.17%) | 1 |
| **Unknown** | 7,372,554 B (7.03 MiB) (87.89%) | 924 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,050 |
| **Coverage %** | **12.11%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,218 / 2,050 (59.41%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,124 · 162,688 B (158.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004BC474` | 2,428,736 B (2.32 MiB) | `1.490` bits/B | 0 |
| `0x0019A354` | 286,376 B (279.7 KiB) | `5.071` bits/B | 0 |
| `0x00112624` | 231,508 B (226.1 KiB) | `6.318` bits/B | 0 |
| `0x00494028` | 164,908 B (161.0 KiB) | `2.096` bits/B | 0 |
| `0x0029C228` | 162,520 B (158.7 KiB) | `6.251` bits/B | 0 |

- **Download Asset Map:** [`ARBE-r0-07e2ac34326977a7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ARBE-r0-07e2ac34326977a7.asset-map.json.gz) (126,077 B (123.1 KiB))

```sh
gzip -dk ARBE-r0-07e2ac34326977a7.asset-map.json.gz && gbakit map verify rom.gba ARBE-r0-07e2ac34326977a7.asset-map.json
gbakit assets export rom.gba --asset-map ARBE-r0-07e2ac34326977a7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`624` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `33` ROM pointer tables (`≥32` entries, `10` `≥200`) · `93` relative `u32` TOCs · `602` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Static Password Lookup Table (`static_password_table`)
- **Static Password Table(s):** `0x3f8c36`
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002878`, `0x0405d4`, `0x04060c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x040968`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
