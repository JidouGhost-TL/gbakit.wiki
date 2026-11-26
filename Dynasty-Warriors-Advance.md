# Dynasty Warriors Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B36E-r0-77cab00b06ce4fc7.html)** · **[Save Format Map](Dynasty-Warriors-Advance-Save-map)**

- **Full Release Title:** Dynasty Warriors Advance (USA)
- **Game Code / Family:** `B36E` / `B36`
- **Release Key:** `B36E-r0-77cab00b06ce4fc7`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x081abf76)
- **Button Sequence:** `A, B, L, R, UP, DOWN, LEFT, RIGHT, START, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03005C33` · **ROM Table Address:** `0x081abf76`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B36E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B36E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B36E_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dynasty Warriors Advance Save Map](Dynasty-Warriors-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dynasty-warriors-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 142,848 B (139.5 KiB) (0.85%) | 2,751 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,413,140 B (3.26 MiB) (20.34%) | 1 |
| **Unknown** | 13,221,228 B (12.61 MiB) (78.80%) | 2,646 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 5,398 |
| **Coverage %** | **21.20%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,825 / 5,398 (52.33%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,749 · 140,768 B (137.5 KiB)) · `audio.m4a-song-table` (1 · 1,888 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0015D4DC` | 8,038,824 B (7.67 MiB) | `5.776` bits/B | 0 |
| `0x009085E4` | 3,892,616 B (3.71 MiB) | `7.258` bits/B | 8 |
| `0x000A0E34` | 67,312 B (65.7 KiB) | `6.748` bits/B | 0 |
| `0x000B9A58` | 64,264 B (62.8 KiB) | `6.710` bits/B | 0 |
| `0x00041F14` | 57,832 B (56.5 KiB) | `6.628` bits/B | 0 |

- **Download Asset Map:** [`B36E-r0-77cab00b06ce4fc7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B36E-r0-77cab00b06ce4fc7.asset-map.json.gz) (330,651 B (322.9 KiB))

```sh
gzip -dk B36E-r0-77cab00b06ce4fc7.asset-map.json.gz && gbakit map verify rom.gba B36E-r0-77cab00b06ce4fc7.asset-map.json
gbakit assets export rom.gba --asset-map B36E-r0-77cab00b06ce4fc7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`6,710` ASCII strings · `8` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `78` ROM pointer tables (`≥32` entries, `9` `≥200`) · `465` relative `u32` TOCs · `258` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0015a0`, `0x0015e8`, `0x001844` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00195c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x412d54`, `0x457046`, `0x464812`, `0x4746c6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
