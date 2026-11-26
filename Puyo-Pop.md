# Puyo Pop

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APYE-r0-dedbf64eebeac72a.html)**

- **Full Release Title:** Puyo Pop (USA) (En,Ja)
- **Game Code / Family:** `APYE` / `APY`
- **Release Key:** `APYE-r0-dedbf64eebeac72a`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/APYE-r0-dedbf64eebeac72a-boot.png) ![Loaded](screenshots/APYE-r0-dedbf64eebeac72a-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08025240)
- **Button Sequence:** `A, B, RIGHT, LEFT, R, L`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03003EBE` · **ROM Table Address:** `0x08025240`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify APYE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 176,140 B (172.0 KiB) (2.10%) | 577 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,872,816 B (1.79 MiB) (22.33%) | 1 |
| **Unknown** | 6,339,652 B (6.05 MiB) (75.57%) | 508 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,086 |
| **Coverage %** | **24.43%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 600 / 1,086 (55.25%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (574 · 158,528 B (154.8 KiB)) · `rom.multiboot` (1 · 10,236 B (10.0 KiB)) · `audio.m4a-song-table` (1 · 7,184 B (7.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002D6278` | 2,577,944 B (2.46 MiB) | `6.984` bits/B | 0 |
| `0x0056B1A8` | 221,756 B (216.6 KiB) | `6.280` bits/B | 2 |
| `0x005BD1CC` | 159,496 B (155.8 KiB) | `6.464` bits/B | 0 |
| `0x005E42D4` | 140,976 B (137.7 KiB) | `6.154` bits/B | 0 |
| `0x00220044` | 123,860 B (121.0 KiB) | `6.084` bits/B | 0 |

- **Download Asset Map:** [`APYE-r0-dedbf64eebeac72a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/APYE-r0-dedbf64eebeac72a.asset-map.json.gz) (66,407 B (64.9 KiB))

```sh
gzip -dk APYE-r0-dedbf64eebeac72a.asset-map.json.gz && gbakit map verify rom.gba APYE-r0-dedbf64eebeac72a.asset-map.json
gbakit assets export rom.gba --asset-map APYE-r0-dedbf64eebeac72a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `0` `≥200`) · `5` relative `u32` TOCs · `161` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x1d7ed8`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01a3ac`, `0x01a408`, `0x01a7d4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01a4c8`, `0x01a52c`, `0x01a598`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0235ea`, `0x306632`, `0x313d36`, `0x342b92`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
