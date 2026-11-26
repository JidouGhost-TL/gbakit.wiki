# Crash Bandicoot - The Huge Adventure

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ACQE-r0-6be639d1db218ca2.html)**

- **Full Release Title:** Crash Bandicoot - The Huge Adventure (USA)
- **Game Code / Family:** `ACQE` / `ACQ`
- **Release Key:** `ACQE-r0-6be639d1db218ca2`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ACQE-r0-6be639d1db218ca2-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** All Gems / Relic Unlock & World Warp
- **Button Sequence:** `DOWN, DOWN, UP, DOWN, RIGHT, DOWN, UP, DOWN, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02001000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Aku Aku sound chime and all world warp room portals unlocked

```sh
gbakit cheat verify ACEE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ACEE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ACEE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `121` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,881,863 B (1.79 MiB) (22.43%) | 1,087 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 114,300 B (111.6 KiB) (1.36%) | 1 |
| **Unknown** | 6,392,445 B (6.10 MiB) (76.20%) | 888 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,976 |
| **Coverage %** | **23.80%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,137 / 1,976 (57.54%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (98 · 883,320 B (862.6 KiB)) · `audio.gax-sample` (116 · 879,727 B (859.1 KiB)) · `gfx.gba-palette` (872 · 118,624 B (115.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005A7EF0` | 458,888 B (448.1 KiB) | `7.549` bits/B | 0 |
| `0x00301290` | 457,036 B (446.3 KiB) | `3.720` bits/B | 0 |
| `0x00370BFC` | 390,148 B (381.0 KiB) | `4.003` bits/B | 0 |
| `0x0026EF2C` | 295,624 B (288.7 KiB) | `6.934` bits/B | 7 |
| `0x0043CB10` | 246,784 B (241.0 KiB) | `4.277` bits/B | 0 |

- **Download Asset Map:** [`ACQE-r0-6be639d1db218ca2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ACQE-r0-6be639d1db218ca2.asset-map.json.gz) (122,588 B (119.7 KiB))

```sh
gzip -dk ACQE-r0-6be639d1db218ca2.asset-map.json.gz && gbakit map verify rom.gba ACQE-r0-6be639d1db218ca2.asset-map.json
gbakit assets export rom.gba --asset-map ACQE-r0-6be639d1db218ca2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`260` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `5` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `48` ROM pointer tables (`≥32` entries, `2` `≥200`) · `53` relative `u32` TOCs · `337` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001da8`, `0x001fc0`, `0x002250` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002844`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4d9d26`, `0x4d9d50`, `0x505452`, `0x509ef4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
