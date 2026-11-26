# Fruits Mura no Doubutsu-tachi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFDJ-r0-49fe94ecc6e0f4a4.html)**

- **Full Release Title:** Fruits Mura no Doubutsu-tachi (Japan)
- **Game Code / Family:** `BFDJ` / `BFD`
- **Release Key:** `BFDJ-r0-49fe94ecc6e0f4a4`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BFDJ-r0-49fe94ecc6e0f4a4-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0829dd90)
- **Button Sequence:** `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300101D` · **ROM Table Address:** `0x0829dd90`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BFDJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BFDJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BFDJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BFDJ` (`BFDJ-r2-d100ab6aeb688b46`, header family `BFD`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 151,904 B (148.3 KiB) (1.81%) | 1,502 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,581,764 B (2.46 MiB) (30.78%) | 1 |
| **Unknown** | 5,654,940 B (5.39 MiB) (67.41%) | 1,389 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,892 |
| **Coverage %** | **32.59%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,637 / 2,892 (56.60%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,500 · 150,720 B (147.2 KiB)) · `audio.m4a-song-table` (1 · 992 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001275D0` | 500,276 B (488.6 KiB) | `6.327` bits/B | 0 |
| `0x002AC708` | 204,832 B (200.0 KiB) | `4.227` bits/B | 1 |
| `0x003B0020` | 188,444 B (184.0 KiB) | `4.926` bits/B | 0 |
| `0x001F090C` | 157,660 B (154.0 KiB) | `7.531` bits/B | 0 |
| `0x00383860` | 138,084 B (134.8 KiB) | `5.137` bits/B | 0 |

- **Download Asset Map:** [`BFDJ-r2-d100ab6aeb688b46.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BFDJ-r2-d100ab6aeb688b46.asset-map.json.gz) (179,039 B (174.8 KiB))

```sh
gzip -dk BFDJ-r2-d100ab6aeb688b46.asset-map.json.gz && gbakit map verify rom.gba BFDJ-r2-d100ab6aeb688b46.asset-map.json
gbakit assets export rom.gba --asset-map BFDJ-r2-d100ab6aeb688b46.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`15` ASCII strings · `8` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `40` · Huffman `0x13`: `3` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `113` ROM pointer tables (`≥32` entries, `14` `≥200`) · `3` relative `u32` TOCs · `253` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0133dc`, `0x0209a4`, `0x020a20` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x020c60`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
