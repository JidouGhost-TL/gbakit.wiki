# Pac-Man Collection

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APCE-r0-87eb602a50fc80f2.html)**

- **Full Release Title:** Pac-Man Collection (USA)
- **Game Code / Family:** `APCE` / `APC`
- **Release Key:** `APCE-r0-87eb602a50fc80f2`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `None / unknown`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0806d272)
- **Button Sequence:** `A, SELECT, RIGHT, UP, START, RIGHT, LEFT, UP`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002A78` · **ROM Table Address:** `0x0806d272`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify APCE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/APCE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/APCE_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 67,584 B (66.0 KiB) (1.61%) | 427 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 16,321 B (15.9 KiB) (0.39%) | 1 |
| **Unknown** | 4,110,399 B (3.92 MiB) (98.00%) | 399 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 827 |
| **Coverage %** | **2.00%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 452 / 827 (54.66%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (426 · 67,392 B (65.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003122E0` | 957,791 B (935.3 KiB) | `7.443` bits/B | 0 |
| `0x002288C0` | 751,648 B (734.0 KiB) | `7.399` bits/B | 0 |
| `0x001A9088` | 399,648 B (390.3 KiB) | `7.096` bits/B | 0 |
| `0x00152778` | 188,432 B (184.0 KiB) | `6.956` bits/B | 0 |
| `0x0020A9C8` | 120,632 B (117.8 KiB) | `7.555` bits/B | 0 |

- **Download Asset Map:** [`APCE-r0-87eb602a50fc80f2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/APCE-r0-87eb602a50fc80f2.asset-map.json.gz) (49,416 B (48.3 KiB))

```sh
gzip -dk APCE-r0-87eb602a50fc80f2.asset-map.json.gz && gbakit map verify rom.gba APCE-r0-87eb602a50fc80f2.asset-map.json
gbakit assets export rom.gba --asset-map APCE-r0-87eb602a50fc80f2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`116` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `1` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `1` `≥200`) · `8` relative `u32` TOCs · `253` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a1afe`, `0x0a3402`, `0x1c9dba`, `0x331e68`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
