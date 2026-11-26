# Moto Racer Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A9ME-r0-2d389319f9e4edd6.html)**

- **Full Release Title:** Moto Racer Advance (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `A9ME` / `A9M`
- **Release Key:** `A9ME-r0-2d389319f9e4edd6`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A9ME-r0-2d389319f9e4edd6-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0801c8a0)
- **Button Sequence:** `DOWN, A, A, UP, B, B, DOWN, B, A, UP, A, B`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000E29` · **ROM Table Address:** `0x0801c8a0`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A9ME
```

## Assets, Graphics & Audio


## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 57,831 B (56.5 KiB) (1.38%) | 105 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 15,400 B (15.0 KiB) (0.37%) | 1 |
| **Unknown** | 4,121,073 B (3.93 MiB) (98.25%) | 104 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 210 |
| **Coverage %** | **1.75%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 107 / 210 (50.95%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (2 · 36,615 B (35.8 KiB)) · `gfx.gba-palette` (102 · 21,024 B (20.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001C01C0` | 589,376 B (575.6 KiB) | `5.364` bits/B | 0 |
| `0x00113D20` | 280,824 B (274.2 KiB) | `6.941` bits/B | 0 |
| `0x003B86B8` | 253,424 B (247.5 KiB) | `6.869` bits/B | 0 |
| `0x00370138` | 215,556 B (210.5 KiB) | `2.548` bits/B | 0 |
| `0x0017B1C0` | 215,108 B (210.1 KiB) | `7.290` bits/B | 0 |

- **Download Asset Map:** [`A9ME-r0-2d389319f9e4edd6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A9ME-r0-2d389319f9e4edd6.asset-map.json.gz) (13,486 B (13.2 KiB))

```sh
gzip -dk A9ME-r0-2d389319f9e4edd6.asset-map.json.gz && gbakit map verify rom.gba A9ME-r0-2d389319f9e4edd6.asset-map.json
gbakit assets export rom.gba --asset-map A9ME-r0-2d389319f9e4edd6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`32` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `61` · LZ77 `0x11/12`: `44` · Huffman `0x13`: `23` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `2` ROM pointer tables (`≥32` entries, `0` `≥200`) · `138` relative `u32` TOCs · `112` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0375ca`, `0x0384b4`, `0x03a1ac`, `0x03b738`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
