# 3 Games in One! - Super Breakout + Millipede + Lunar Lander

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B62E-r0-c0ffe65ffa6c612c.html)**

- **Full Release Title:** 3 Games in One! - Super Breakout + Millipede + Lunar Lander (USA)
- **Game Code / Family:** `B62E` / `B62`
- **Release Key:** `B62E-r0-c0ffe65ffa6c612c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B62E-r0-c0ffe65ffa6c612c-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080f6cf8)
- **Button Sequence:** `LEFT, A, DOWN, B, UP, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030013B1` · **ROM Table Address:** `0x080f6cf8`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B62E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B62E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B62E_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 26,784 B (26.2 KiB) (0.64%) | 157 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,097,152 B (2.00 MiB) (50.00%) | 1 |
| **Unknown** | 2,070,368 B (1.97 MiB) (49.36%) | 128 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 286 |
| **Coverage %** | **50.64%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 175 / 286 (61.19%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (156 · 26,592 B (26.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000867E0` | 452,464 B (441.9 KiB) | `5.293` bits/B | 0 |
| `0x00162270` | 234,684 B (229.2 KiB) | `7.419` bits/B | 0 |
| `0x00040114` | 215,760 B (210.7 KiB) | `6.363` bits/B | 0 |
| `0x001CCB60` | 210,080 B (205.2 KiB) | `0.815` bits/B | 0 |
| `0x0019B92C` | 162,872 B (159.1 KiB) | `6.045` bits/B | 0 |

- **Download Asset Map:** [`B62E-r0-c0ffe65ffa6c612c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B62E-r0-c0ffe65ffa6c612c.asset-map.json.gz) (19,159 B (18.7 KiB))

```sh
gzip -dk B62E-r0-c0ffe65ffa6c612c.asset-map.json.gz && gbakit map verify rom.gba B62E-r0-c0ffe65ffa6c612c.asset-map.json
gbakit assets export rom.gba --asset-map B62E-r0-c0ffe65ffa6c612c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `10` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `1` `≥200`) · `15` relative `u32` TOCs · `56` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
