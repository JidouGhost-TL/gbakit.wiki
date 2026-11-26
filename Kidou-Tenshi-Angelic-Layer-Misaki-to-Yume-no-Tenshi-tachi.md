# Kidou Tenshi Angelic Layer - Misaki to Yume no Tenshi-tachi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AALJ-r0-189fac5bc0950488.html)**

- **Full Release Title:** Kidou Tenshi Angelic Layer - Misaki to Yume no Tenshi-tachi (Japan)
- **Game Code / Family:** `AALJ` / `AAL`
- **Release Key:** `AALJ-r0-189fac5bc0950488`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AALJ-r0-189fac5bc0950488-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Secret Gallery & Sound Test Unlock
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, A, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002200`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Secret gallery and sound test unlocked; visual update and IWRAM state transition

```sh
gbakit cheat verify AALJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AALJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AALJ_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 63,776 B (62.3 KiB) (0.76%) | 1,220 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,113,515 B (2.02 MiB) (25.20%) | 1 |
| **Unknown** | 6,211,317 B (5.92 MiB) (74.04%) | 701 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,922 |
| **Coverage %** | **25.96%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,255 / 1,922 (65.30%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,216 · 59,072 B (57.7 KiB)) · `compress.bios-huffman` (2 · 2,656 B (2.6 KiB)) · `audio.m4a-song-table` (1 · 1,856 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000CEB20` | 2,936,744 B (2.80 MiB) | `5.613` bits/B | 0 |
| `0x003AA264` | 2,432,433 B (2.32 MiB) | `7.034` bits/B | 0 |
| `0x00092460` | 127,144 B (124.2 KiB) | `7.080` bits/B | 0 |
| `0x00014E50` | 108,700 B (106.2 KiB) | `6.263` bits/B | 0 |
| `0x000000C0` | 62,292 B (60.8 KiB) | `6.549` bits/B | 0 |

- **Download Asset Map:** [`AALJ-r0-189fac5bc0950488.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AALJ-r0-189fac5bc0950488.asset-map.json.gz) (113,513 B (110.9 KiB))

```sh
gzip -dk AALJ-r0-189fac5bc0950488.asset-map.json.gz && gbakit map verify rom.gba AALJ-r0-189fac5bc0950488.asset-map.json
gbakit assets export rom.gba --asset-map AALJ-r0-189fac5bc0950488.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`2` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `5` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `33` ROM pointer tables (`≥32` entries, `4` `≥200`) · `0` relative `u32` TOCs · `58` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0134d0`, `0x01381c`, `0x013898` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x013c2c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0fb5d0`, `0x1a9712`, `0x1cd17a`, `0x1e4c70`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
