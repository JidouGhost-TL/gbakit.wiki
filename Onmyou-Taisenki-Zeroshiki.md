# Onmyou Taisenki - Zeroshiki

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BITJ-r0-8f2fbdaa5dbad71f.html)**

- **Full Release Title:** Onmyou Taisenki - Zeroshiki (Japan)
- **Game Code / Family:** `BITJ` / `BIT`
- **Release Key:** `BITJ-r0-8f2fbdaa5dbad71f`
- **Engine / SDK Community:** `comm-059`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BITJ-r0-8f2fbdaa5dbad71f-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0812490c)
- **Button Sequence:** `START, RIGHT, LEFT, UP, RIGHT, LEFT, LEFT, UP, START, START, RIGHT, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030047EC` · **ROM Table Address:** `0x0812490c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BITJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BITJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BITJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1671` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 283,334 B (276.7 KiB) (3.38%) | 1,581 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,107,656 B (1.06 MiB) (13.20%) | 1 |
| **Unknown** | 6,997,618 B (6.67 MiB) (83.42%) | 1,421 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,003 |
| **Coverage %** | **16.58%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,607 / 3,003 (53.51%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,497 · 209,184 B (204.3 KiB)) · `compress.bios-lz77` (82 · 73,086 B (71.4 KiB)) · `audio.m4a-song-table` (1 · 872 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001B0200` | 502,452 B (490.7 KiB) | `2.835` bits/B | 0 |
| `0x00501040` | 458,080 B (447.3 KiB) | `7.100` bits/B | 0 |
| `0x005EEC2C` | 255,496 B (249.5 KiB) | `5.400` bits/B | 0 |
| `0x006C1360` | 197,292 B (192.7 KiB) | `7.043` bits/B | 0 |
| `0x0022C634` | 195,744 B (191.2 KiB) | `3.810` bits/B | 0 |

- **Download Asset Map:** [`BITJ-r0-8f2fbdaa5dbad71f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BITJ-r0-8f2fbdaa5dbad71f.asset-map.json.gz) (166,431 B (162.5 KiB))

```sh
gzip -dk BITJ-r0-8f2fbdaa5dbad71f.asset-map.json.gz && gbakit map verify rom.gba BITJ-r0-8f2fbdaa5dbad71f.asset-map.json
gbakit assets export rom.gba --asset-map BITJ-r0-8f2fbdaa5dbad71f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`5` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `227` ROM pointer tables (`≥32` entries, `35` `≥200`) · `10` relative `u32` TOCs · `236` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003888`, `0x003908`, `0x003934` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x003ca8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x296f06`, `0x2a41f2`, `0x50ca28`, `0x59752e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
