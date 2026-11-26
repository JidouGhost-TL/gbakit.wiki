# WTA Tour Tennis

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATEE-r0-0186a981dab18657.html)**

- **Full Release Title:** WTA Tour Tennis (USA)
- **Game Code / Family:** `ATEE` / `ATE`
- **Release Key:** `ATEE-r0-0186a981dab18657`
- **Engine / SDK Community:** `comm-069`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ATEE-r0-0186a981dab18657-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08044b3e)
- **Button Sequence:** `LEFT, START, START, DOWN, RIGHT, RIGHT, L, LEFT, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000482` · **ROM Table Address:** `0x08044b3e`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ATEE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ATEE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ATEE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `172` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 49,672 B (48.5 KiB) (1.18%) | 413 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 318,836 B (311.4 KiB) (7.60%) | 1 |
| **Unknown** | 3,825,796 B (3.65 MiB) (91.21%) | 392 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 806 |
| **Coverage %** | **8.79%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 421 / 806 (52.23%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (411 · 47,712 B (46.6 KiB)) · `audio.m4a-song-table` (1 · 1,768 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0030DC3C` | 486,048 B (474.7 KiB) | `7.920` bits/B | 0 |
| `0x00263BF8` | 335,760 B (327.9 KiB) | `6.501` bits/B | 0 |
| `0x002B5BA8` | 332,636 B (324.8 KiB) | `6.216` bits/B | 0 |
| `0x0024338C` | 133,196 B (130.1 KiB) | `6.339` bits/B | 8 |
| `0x000C25E4` | 113,880 B (111.2 KiB) | `2.841` bits/B | 0 |

- **Download Asset Map:** [`ATEE-r0-0186a981dab18657.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ATEE-r0-0186a981dab18657.asset-map.json.gz) (39,513 B (38.6 KiB))

```sh
gzip -dk ATEE-r0-0186a981dab18657.asset-map.json.gz && gbakit map verify rom.gba ATEE-r0-0186a981dab18657.asset-map.json
gbakit assets export rom.gba --asset-map ATEE-r0-0186a981dab18657.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`4` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `4` `≥200`) · `50` relative `u32` TOCs · `61` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004fb4`, `0x005018`, `0x00503c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005480`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x074fae`, `0x27001e`, `0x378710`, `0x398dc8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
