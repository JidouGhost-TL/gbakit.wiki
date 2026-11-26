# Megaman - Battle Network 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AE2E-r0-61a8324c5179f0f8.html)**

- **Full Release Title:** Megaman - Battle Network 2 (USA)
- **Game Code / Family:** `AE2E` / `AE2`
- **Release Key:** `AE2E-r0-61a8324c5179f0f8`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080e1e1c)
- **Button Sequence:** `SELECT, L, L, R, SELECT, SELECT, R, R, R, B, SELECT, DOWN, DOWN, R, A, START`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002243` · **ROM Table Address:** `0x080e1e1c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AE2E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AE2E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AE2E_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AE2E` (`AE2E-r0-075a077baa4e1810`, header family `AE2`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 465,395 B (454.5 KiB) (5.55%) | 2,343 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 46,676 B (45.6 KiB) (0.56%) | 1 |
| **Unknown** | 7,876,537 B (7.51 MiB) (93.90%) | 2,013 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,357 |
| **Coverage %** | **6.10%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,425 / 4,357 (55.66%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (179 · 276,141 B (269.7 KiB)) · `gfx.gba-palette` (2,161 · 179,552 B (175.3 KiB)) · `compress.bios-huffman` (1 · 7,078 B (6.9 KiB)) · `audio.m4a-song-table` (1 · 2,432 B (2.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00160C28` | 271,384 B (265.0 KiB) | `7.110` bits/B | 0 |
| `0x0063664C` | 170,540 B (166.5 KiB) | `5.549` bits/B | 0 |
| `0x005BFB94` | 127,400 B (124.4 KiB) | `4.760` bits/B | 0 |
| `0x004FB7E0` | 108,552 B (106.0 KiB) | `5.085` bits/B | 0 |
| `0x000F6B24` | 104,552 B (102.1 KiB) | `6.449` bits/B | 8 |

- **Download Asset Map:** [`AE2E-r0-075a077baa4e1810.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AE2E-r0-075a077baa4e1810.asset-map.json.gz) (234,913 B (229.4 KiB))

```sh
gzip -dk AE2E-r0-075a077baa4e1810.asset-map.json.gz && gbakit map verify rom.gba AE2E-r0-075a077baa4e1810.asset-map.json
gbakit assets export rom.gba --asset-map AE2E-r0-075a077baa4e1810.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0xb) (`3` ASCII strings · `11` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `9` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `62` ROM pointer tables (`≥32` entries, `4` `≥200`) · `14` relative `u32` TOCs · `207` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002b2c`, `0x02b5cc`, `0x0e5a68` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x1e6ab0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0579bc`, `0x16e010`, `0x17c88c`, `0x17df5c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
