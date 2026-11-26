# Adventure of Tokyo Disney Sea

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADEJ-r0-9b3935d8729fe469.html)**

- **Full Release Title:** Adventure of Tokyo Disney Sea (Japan)
- **Game Code / Family:** `ADEJ` / `ADE`
- **Release Key:** `ADEJ-r0-9b3935d8729fe469`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ADEJ-r0-9b3935d8729fe469-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080c3500)
- **Button Sequence:** `LEFT, RIGHT, SELECT, START, START, START`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000001` · **ROM Table Address:** `0x080c3500`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ADEJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ADEJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ADEJ_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,368,038 B (1.30 MiB) (32.62%) | 979 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,623,012 B (1.55 MiB) (38.70%) | 1 |
| **Unknown** | 1,203,254 B (1.15 MiB) (28.69%) | 837 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,817 |
| **Coverage %** | **71.31%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,045 / 1,817 (57.51%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (593 · 1,194,613 B (1.14 MiB)) · `compress.bios-rle` (7 · 137,433 B (134.2 KiB)) · `gfx.gba-palette` (377 · 34,624 B (33.8 KiB)) · `audio.m4a-song-table` (1 · 1,176 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00052644` | 384,184 B (375.2 KiB) | `6.808` bits/B | 0 |
| `0x001C0A6A` | 85,574 B (83.6 KiB) | `0.920` bits/B | 0 |
| `0x0002B4DC` | 85,312 B (83.3 KiB) | `7.667` bits/B | 8 |
| `0x000B1338` | 73,736 B (72.0 KiB) | `6.594` bits/B | 0 |
| `0x00040624` | 64,476 B (63.0 KiB) | `6.659` bits/B | 0 |

- **Download Asset Map:** [`ADEJ-r0-9b3935d8729fe469.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ADEJ-r0-9b3935d8729fe469.asset-map.json.gz) (103,301 B (100.9 KiB))

```sh
gzip -dk ADEJ-r0-9b3935d8729fe469.asset-map.json.gz && gbakit map verify rom.gba ADEJ-r0-9b3935d8729fe469.asset-map.json
gbakit assets export rom.gba --asset-map ADEJ-r0-9b3935d8729fe469.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `41` · LZ77 `0x11/12`: `61` · Huffman `0x13`: `24` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `34` ROM pointer tables (`≥32` entries, `4` `≥200`) · `2` relative `u32` TOCs · `159` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05677c`, `0x115fb0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
