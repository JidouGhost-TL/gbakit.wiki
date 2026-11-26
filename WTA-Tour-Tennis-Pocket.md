# WTA Tour Tennis Pocket

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ACIJ-r0-8d28cc42c7637731.html)**

- **Full Release Title:** WTA Tour Tennis Pocket (Japan)
- **Game Code / Family:** `ACIJ` / `ACI`
- **Release Key:** `ACIJ-r0-8d28cc42c7637731`
- **Engine / SDK Community:** `comm-069`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ACIJ-r0-8d28cc42c7637731-boot.png) ![Live VRAM Tiles](screenshots/ACIJ-r0-8d28cc42c7637731-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0804518e)
- **Button Sequence:** `LEFT, START, START, DOWN, RIGHT, RIGHT, L, LEFT, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000482` · **ROM Table Address:** `0x0804518e`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ACIJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ACIJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ACIJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `172` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `777` non-zero tiles · `6` active palettes · VRAM ROM matches: `0/99` · PRAM ROM matches: `0/1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 55,288 B (54.0 KiB) (0.66%) | 431 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 529,448 B (517.0 KiB) (6.31%) | 1 |
| **Unknown** | 7,803,872 B (7.44 MiB) (93.03%) | 413 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 845 |
| **Coverage %** | **6.97%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 438 / 845 (51.83%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (429 · 49,728 B (48.6 KiB)) · `audio.m4a-song-table` (1 · 5,368 B (5.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002C221C` | 1,612,564 B (1.54 MiB) | `5.788` bits/B | 0 |
| `0x004D0F98` | 919,276 B (897.7 KiB) | `6.050` bits/B | 0 |
| `0x00651D04` | 529,592 B (517.2 KiB) | `6.354` bits/B | 0 |
| `0x006D9ECC` | 486,164 B (474.8 KiB) | `7.920` bits/B | 0 |
| `0x0044BD50` | 413,964 B (404.3 KiB) | `5.944` bits/B | 0 |

- **Download Asset Map:** [`ACIJ-r0-8d28cc42c7637731.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ACIJ-r0-8d28cc42c7637731.asset-map.json.gz) (42,121 B (41.1 KiB))

```sh
gzip -dk ACIJ-r0-8d28cc42c7637731.asset-map.json.gz && gbakit map verify rom.gba ACIJ-r0-8d28cc42c7637731.asset-map.json
gbakit assets export rom.gba --asset-map ACIJ-r0-8d28cc42c7637731.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`4` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `17` ROM pointer tables (`≥32` entries, `4` `≥200`) · `50` relative `u32` TOCs · `39` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004f8c`, `0x004ff0`, `0x005014` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005458`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0753ee`, `0x271d8a`, `0x46d302`, `0x49244e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
