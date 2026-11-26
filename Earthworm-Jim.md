# Earthworm Jim

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AEJE-r0-1821cbb636e60d69.html)**

- **Full Release Title:** Earthworm Jim (USA, Europe)
- **Game Code / Family:** `AEJE` / `AEJ`
- **Release Key:** `AEJE-r0-1821cbb636e60d69`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AEJE-r0-1821cbb636e60d69-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Level Skip / Full Plasma Ammo
- **Button Sequence:** `A, B, A, B, LEFT, RIGHT, LEFT, RIGHT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030018A0`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** 'Groovy!' voice sample and stage skips immediately to next level

```sh
gbakit cheat verify AEJE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AEJE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AEJE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `31` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,446,066 B (1.38 MiB) (17.24%) | 628 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 6,942,542 B (6.62 MiB) (82.76%) | 474 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,102 |
| **Coverage %** | **17.24%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 716 / 1,102 (64.97%) | — |

- **Top Identified Formats:** `compress.bios-rle` (31 · 908,729 B (887.4 KiB)) · `audio.gax-sample` (111 · 407,865 B (398.3 KiB)) · `gfx.gba-palette` (485 · 129,280 B (126.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004A08CC` | 589,620 B (575.8 KiB) | `2.150` bits/B | 0 |
| `0x007A7C9C` | 361,316 B (352.8 KiB) | `6.618` bits/B | 0 |
| `0x005F8080` | 182,324 B (178.1 KiB) | `2.465` bits/B | 0 |
| `0x00191080` | 179,712 B (175.5 KiB) | `0.964` bits/B | 0 |
| `0x00530820` | 158,644 B (154.9 KiB) | `2.811` bits/B | 0 |

- **Download Asset Map:** [`AEJE-r0-1821cbb636e60d69.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AEJE-r0-1821cbb636e60d69.asset-map.json.gz) (68,563 B (67.0 KiB))

```sh
gzip -dk AEJE-r0-1821cbb636e60d69.asset-map.json.gz && gbakit map verify rom.gba AEJE-r0-1821cbb636e60d69.asset-map.json
gbakit assets export rom.gba --asset-map AEJE-r0-1821cbb636e60d69.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `23` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `1` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `197` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07cbaa`, `0x347072`, `0x359586`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
