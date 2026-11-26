# GetBackers Dakkanya - Jagan Fuuin!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BGFJ-r0-bda2899d0715f62f.html)**

- **Full Release Title:** GetBackers Dakkanya - Jagan Fuuin! (Japan)
- **Game Code / Family:** `BGFJ` / `BGF`
- **Release Key:** `BGFJ-r0-bda2899d0715f62f`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BGFJ-r0-bda2899d0715f62f-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x08300a00)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000269` · **ROM Table Address:** `0x08300a00`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BGFJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BGFJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BGFJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `656` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,347,934 B (2.24 MiB) (13.99%) | 2,837 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,048 B (2.0 KiB) (0.01%) | 1 |
| **Unknown** | 14,427,234 B (13.76 MiB) (85.99%) | 2,553 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 5,391 |
| **Coverage %** | **14.01%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,084 / 5,391 (57.21%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (691 · 1,783,496 B (1.70 MiB)) · `gfx.gba-palette` (2,143 · 538,976 B (526.3 KiB)) · `compress.bios-huffman` (1 · 17,390 B (17.0 KiB)) · `audio.m4a-song-table` (1 · 7,880 B (7.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00C5116C` | 1,891,700 B (1.80 MiB) | `7.234` bits/B | 0 |
| `0x00B41E28` | 758,576 B (740.8 KiB) | `7.052` bits/B | 0 |
| `0x0026B3E4` | 268,344 B (262.1 KiB) | `1.685` bits/B | 0 |
| `0x00E3D0E8` | 186,556 B (182.2 KiB) | `7.318` bits/B | 0 |
| `0x00E95688` | 179,304 B (175.1 KiB) | `7.156` bits/B | 0 |

- **Download Asset Map:** [`BGFJ-r0-bda2899d0715f62f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BGFJ-r0-bda2899d0715f62f.asset-map.json.gz) (319,631 B (312.1 KiB))

```sh
gzip -dk BGFJ-r0-bda2899d0715f62f.asset-map.json.gz && gbakit map verify rom.gba BGFJ-r0-bda2899d0715f62f.asset-map.json
gbakit assets export rom.gba --asset-map BGFJ-r0-bda2899d0715f62f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`16` ASCII strings · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `28` · LZ77 `0x11/12`: `47` · Huffman `0x13`: `19` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `31` ROM pointer tables (`≥32` entries, `5` `≥200`) · `43` relative `u32` TOCs · `373` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x10035a`, `0x158e12`, `0x15ee3e`, `0x1735e0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
