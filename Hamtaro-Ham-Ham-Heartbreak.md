# Hamtaro - Ham-Ham Heartbreak

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AH3E-r0-06f359a322fdba92.html)**

- **Full Release Title:** Hamtaro - Ham-Ham Heartbreak (USA)
- **Game Code / Family:** `AH3E` / `AH3`
- **Release Key:** `AH3E-r0-06f359a322fdba92`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080920f0)
- **Button Sequence:** `RIGHT, START, A, B, START, START, LEFT, RIGHT, RIGHT, START, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300133C` · **ROM Table Address:** `0x080920f0`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AH3E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AH3E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AH3E_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,563,653 B (1.49 MiB) (18.64%) | 3,129 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,260,232 B (1.20 MiB) (15.02%) | 1 |
| **Unknown** | 5,564,723 B (5.31 MiB) (66.34%) | 2,734 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,864 |
| **Coverage %** | **33.66%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,184 / 5,864 (54.30%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (2,382 · 1,451,125 B (1.38 MiB)) · `gfx.gba-palette` (743 · 42,016 B (41.0 KiB)) · `compress.bios-huffman` (1 · 36,924 B (36.1 KiB)) · `compress.bios-rle` (1 · 30,628 B (29.9 KiB)) · `audio.m4a-song-table` (1 · 2,768 B (2.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0060037C` | 339,668 B (331.7 KiB) | `6.796` bits/B | 0 |
| `0x0066FC30` | 264,200 B (258.0 KiB) | `6.027` bits/B | 0 |
| `0x0057CE94` | 257,812 B (251.8 KiB) | `6.354` bits/B | 0 |
| `0x005C3158` | 196,736 B (192.1 KiB) | `6.261` bits/B | 0 |
| `0x0052BD50` | 147,796 B (144.3 KiB) | `6.421` bits/B | 0 |

- **Download Asset Map:** [`AH3E-r0-06f359a322fdba92.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AH3E-r0-06f359a322fdba92.asset-map.json.gz) (348,632 B (340.5 KiB))

```sh
gzip -dk AH3E-r0-06f359a322fdba92.asset-map.json.gz && gbakit map verify rom.gba AH3E-r0-06f359a322fdba92.asset-map.json
gbakit assets export rom.gba --asset-map AH3E-r0-06f359a322fdba92.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`4` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `60` · LZ77 `0x11/12`: `57` · Huffman `0x13`: `4` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `57` ROM pointer tables (`≥32` entries, `6` `≥200`) · `0` relative `u32` TOCs · `228` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x010d4c`, `0x010d80`, `0x011014` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01100c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x26c510`, `0x29a41c`, `0x2b1be6`, `0x2e134c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
