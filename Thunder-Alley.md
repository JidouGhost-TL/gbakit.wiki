# Thunder Alley

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTHE-r0-a36d8b077397c250.html)**

- **Full Release Title:** Thunder Alley (USA)
- **Game Code / Family:** `BTHE` / `BTH`
- **Release Key:** `BTHE-r0-a36d8b077397c250`
- **Engine / SDK Community:** `comm-036`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BTHE-r0-a36d8b077397c250-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x08062fd8)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300544F` · **ROM Table Address:** `0x08062fd8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BTHE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BTHE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BTHE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 52,970 B (51.7 KiB) (1.26%) | 550 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,105,866 B (1.05 MiB) (26.37%) | 1 |
| **Unknown** | 3,035,468 B (2.89 MiB) (72.37%) | 412 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 963 |
| **Coverage %** | **27.63%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 603 / 963 (62.62%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (548 · 52,576 B (51.3 KiB)) · `compress.bios-huffman` (1 · 202 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0018FA8C` | 1,280,992 B (1.22 MiB) | `6.652` bits/B | 1 |
| `0x0000E0D4` | 108,716 B (106.2 KiB) | `7.014` bits/B | 0 |
| `0x002D9020` | 102,422 B (100.0 KiB) | `7.461` bits/B | 0 |
| `0x0015EE20` | 91,096 B (89.0 KiB) | `3.291` bits/B | 0 |
| `0x000F7E54` | 41,016 B (40.1 KiB) | `1.544` bits/B | 0 |

- **Download Asset Map:** [`BTHE-r0-a36d8b077397c250.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BTHE-r0-a36d8b077397c250.asset-map.json.gz) (61,790 B (60.3 KiB))

```sh
gzip -dk BTHE-r0-a36d8b077397c250.asset-map.json.gz && gbakit map verify rom.gba BTHE-r0-a36d8b077397c250.asset-map.json
gbakit assets export rom.gba --asset-map BTHE-r0-a36d8b077397c250.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`80` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `2` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `1` `≥200`) · `29` relative `u32` TOCs · `262` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1a76bc`, `0x1f6a86`, `0x2475e4`, `0x27e4a6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
