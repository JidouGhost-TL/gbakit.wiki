# J.League Pocket

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJPJ-r0-def809b1b6c12336.html)** · **[Save Format Map](J-League-Pocket-Save-map)**

- **Full Release Title:** J.League Pocket (Japan)
- **Game Code / Family:** `AJPJ` / `AJP`
- **Release Key:** `AJPJ-r0-def809b1b6c12336`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08062658)
- **Button Sequence:** `UP, UP, DOWN, DOWN, RIGHT, LEFT, RIGHT, LEFT, A, B, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000970` · **ROM Table Address:** `0x08062658`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AJPJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AJPJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AJPJ_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[J.League Pocket Save Map](J-League-Pocket-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/j-league-pocket/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V110`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AJPJ` (`AJPJ-r1-1e32b563187732db`, header family `AJP`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 125,084 B (122.2 KiB) (1.49%) | 823 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,380,180 B (1.32 MiB) (16.45%) | 1 |
| **Unknown** | 6,883,344 B (6.56 MiB) (82.06%) | 738 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,562 |
| **Coverage %** | **17.94%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 852 / 1,562 (54.55%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (821 · 123,712 B (120.8 KiB)) · `compress.bios-rle` (1 · 1,180 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004C30DC` | 2,015,184 B (1.92 MiB) | `7.086` bits/B | 0 |
| `0x00360D50` | 687,024 B (670.9 KiB) | `7.267` bits/B | 0 |
| `0x00427C80` | 635,964 B (621.1 KiB) | `7.320` bits/B | 0 |
| `0x00180814` | 401,692 B (392.3 KiB) | `7.324` bits/B | 0 |
| `0x0030A8EC` | 353,348 B (345.1 KiB) | `6.816` bits/B | 0 |

- **Download Asset Map:** [`AJPJ-r1-1e32b563187732db.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AJPJ-r1-1e32b563187732db.asset-map.json.gz) (92,581 B (90.4 KiB))

```sh
gzip -dk AJPJ-r1-1e32b563187732db.asset-map.json.gz && gbakit map verify rom.gba AJPJ-r1-1e32b563187732db.asset-map.json
gbakit assets export rom.gba --asset-map AJPJ-r1-1e32b563187732db.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`1` ASCII strings · `156` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `5` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `32` ROM pointer tables (`≥32` entries, `7` `≥200`) · `4` relative `u32` TOCs · `85` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1062e0`, `0x180e50`, `0x190b86`, `0x19d88a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
