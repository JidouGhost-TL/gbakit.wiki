# Magical Quest 2 Starring Mickey & Minnie

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AQME-r0-31e35fbd67edbbf1.html)**

- **Full Release Title:** Magical Quest 2 Starring Mickey & Minnie (USA) (En,Fr,De)
- **Game Code / Family:** `AQME` / `AQM`
- **Release Key:** `AQME-r0-31e35fbd67edbbf1`
- **Engine / SDK Community:** `comm-040`
- **Battery Save Media:** `None / unknown`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0806ddd4)
- **Button Sequence:** `DOWN, A, B, SELECT, START, RIGHT, LEFT, UP, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03001729` · **ROM Table Address:** `0x0806ddd4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AQME
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AQME_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AQME_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 43,520 B (42.5 KiB) (1.04%) | 383 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 112,092 B (109.5 KiB) (2.67%) | 1 |
| **Unknown** | 4,038,692 B (3.85 MiB) (96.29%) | 333 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 717 |
| **Coverage %** | **3.71%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 390 / 717 (54.39%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (360 · 30,720 B (30.0 KiB)) · `compress.bios-huffman` (1 · 5,886 B (5.7 KiB)) · `studio.is-asc03` (20 · 4,450 B (4.3 KiB)) · `audio.m4a-song-table` (1 · 2,272 B (2.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000A5F20` | 542,008 B (529.3 KiB) | `6.976` bits/B | 0 |
| `0x002BDC70` | 341,200 B (333.2 KiB) | `6.709` bits/B | 0 |
| `0x00207E48` | 274,376 B (267.9 KiB) | `6.622` bits/B | 0 |
| `0x003A846C` | 239,592 B (234.0 KiB) | `6.807` bits/B | 0 |
| `0x001D0FD0` | 155,552 B (151.9 KiB) | `6.206` bits/B | 0 |

- **Download Asset Map:** [`AQME-r0-31e35fbd67edbbf1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AQME-r0-31e35fbd67edbbf1.asset-map.json.gz) (46,306 B (45.2 KiB))

```sh
gzip -dk AQME-r0-31e35fbd67edbbf1.asset-map.json.gz && gbakit map verify rom.gba AQME-r0-31e35fbd67edbbf1.asset-map.json
gbakit assets export rom.gba --asset-map AQME-r0-31e35fbd67edbbf1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`13` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `5` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `37` ROM pointer tables (`≥32` entries, `5` `≥200`) · `1` relative `u32` TOCs · `137` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0090e8`, `0x00926c`, `0x0092ec` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x009264`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f8098`, `0x12c1fa`, `0x20c0ae`, `0x216536`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
