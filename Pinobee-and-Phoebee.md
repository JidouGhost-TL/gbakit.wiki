# Pinobee & Phoebee

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AP6J-r0-5e89bcd1d9a3d58c.html)**

- **Full Release Title:** Pinobee & Phoebee (Japan)
- **Game Code / Family:** `AP6J` / `AP6`
- **Release Key:** `AP6J-r0-5e89bcd1d9a3d58c`
- **Engine / SDK Community:** `comm-028`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AP6J-r0-5e89bcd1d9a3d58c-boot.png) ![Live VRAM Tiles](screenshots/AP6J-r0-5e89bcd1d9a3d58c-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0805079a)
- **Button Sequence:** `L, R, L, R, LEFT, RIGHT, UP, DOWN, L, R, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000090` · **ROM Table Address:** `0x0805079a`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AP6J
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AP6J_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AP6J_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `960` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/121` · PRAM ROM matches: `2/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 172,849 B (168.8 KiB) (2.06%) | 944 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 324,028 B (316.4 KiB) (3.86%) | 1 |
| **Unknown** | 7,891,731 B (7.53 MiB) (94.08%) | 643 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,588 |
| **Coverage %** | **5.92%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 992 / 1,588 (62.47%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (941 · 167,392 B (163.5 KiB)) · `compress.bios-rle` (1 · 4,113 B (4.0 KiB)) · `audio.m4a-song-table` (1 · 1,152 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002E56AC` | 516,168 B (504.1 KiB) | `4.870` bits/B | 0 |
| `0x00545B10` | 393,672 B (384.4 KiB) | `7.696` bits/B | 1 |
| `0x0009F9E0` | 268,592 B (262.3 KiB) | `6.511` bits/B | 0 |
| `0x004F8358` | 246,420 B (240.6 KiB) | `7.575` bits/B | 1 |
| `0x0072D3C4` | 236,336 B (230.8 KiB) | `7.754` bits/B | 0 |

- **Download Asset Map:** [`AP6J-r0-5e89bcd1d9a3d58c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AP6J-r0-5e89bcd1d9a3d58c.asset-map.json.gz) (90,375 B (88.3 KiB))

```sh
gzip -dk AP6J-r0-5e89bcd1d9a3d58c.asset-map.json.gz && gbakit map verify rom.gba AP6J-r0-5e89bcd1d9a3d58c.asset-map.json
gbakit assets export rom.gba --asset-map AP6J-r0-5e89bcd1d9a3d58c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `7` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `32` ROM pointer tables (`≥32` entries, `11` `≥200`) · `3` relative `u32` TOCs · `165` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0575d0`, `0x50d906`, `0x50fcba`, `0x51d1a2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
