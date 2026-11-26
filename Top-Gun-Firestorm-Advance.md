# Top Gun - Firestorm Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATGE-r0-1151b7b986881300.html)**

- **Full Release Title:** Top Gun - Firestorm Advance (USA, Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `ATGE` / `ATG`
- **Release Key:** `ATGE-r0-1151b7b986881300`
- **Engine / SDK Community:** `comm-026`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ATGE-r0-1151b7b986881300-boot.png) ![Live VRAM Tiles](screenshots/ATGE-r0-1151b7b986881300-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0809c0b4)
- **Button Sequence:** `RIGHT, A, LEFT, A, DOWN, A, UP, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300750A` · **ROM Table Address:** `0x0809c0b4`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ATGE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ATGE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ATGE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `1966` non-zero tiles · `32` active palettes · VRAM ROM matches: `0/246` · PRAM ROM matches: `4/4`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 167,488 B (163.6 KiB) (3.99%) | 1,494 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 25,576 B (25.0 KiB) (0.61%) | 1 |
| **Unknown** | 4,001,240 B (3.82 MiB) (95.40%) | 1,226 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,721 |
| **Coverage %** | **4.60%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,632 / 2,721 (59.98%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,493 · 167,296 B (163.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002E3C48` | 1,138,640 B (1.09 MiB) | `4.035` bits/B | 0 |
| `0x00050828` | 273,740 B (267.3 KiB) | `6.139` bits/B | 0 |
| `0x000007CC` | 79,932 B (78.1 KiB) | `6.707` bits/B | 0 |
| `0x0024A6A4` | 76,592 B (74.8 KiB) | `7.486` bits/B | 1 |
| `0x00040324` | 65,252 B (63.7 KiB) | `6.510` bits/B | 0 |

- **Download Asset Map:** [`ATGE-r0-1151b7b986881300.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ATGE-r0-1151b7b986881300.asset-map.json.gz) (168,055 B (164.1 KiB))

```sh
gzip -dk ATGE-r0-1151b7b986881300.asset-map.json.gz && gbakit map verify rom.gba ATGE-r0-1151b7b986881300.asset-map.json
gbakit assets export rom.gba --asset-map ATGE-r0-1151b7b986881300.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `3` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `28` ROM pointer tables (`≥32` entries, `12` `≥200`) · `0` relative `u32` TOCs · `150` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01706c`, `0x017230`, `0x017280` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x017228`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x017b1e`, `0x12e1cc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
