# Double Dragon Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BDDE-r0-74980ab53400da28.html)**

- **Full Release Title:** Double Dragon Advance (USA)
- **Game Code / Family:** `BDDE` / `BDD`
- **Release Key:** `BDDE-r0-74980ab53400da28`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BDDE-r0-74980ab53400da28-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Extra 10 Credits & Secret Character Select
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02038D66`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Internal cheat flag set at EWRAM 0x02038D66; unlocks secret characters/modes

```sh
gbakit cheat verify BDDE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BDDE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BDDE_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 628,696 B (614.0 KiB) (14.99%) | 747 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 90,256 B (88.1 KiB) (2.15%) | 1 |
| **Unknown** | 3,475,352 B (3.31 MiB) (82.86%) | 664 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,412 |
| **Coverage %** | **17.14%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 774 / 1,412 (54.82%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (22 · 565,928 B (552.7 KiB)) · `gfx.gba-palette` (723 · 61,056 B (59.6 KiB)) · `audio.m4a-song-table` (1 · 1,520 B (1.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002D3890` | 275,416 B (269.0 KiB) | `6.851` bits/B | 0 |
| `0x001CE72C` | 137,432 B (134.2 KiB) | `3.747` bits/B | 0 |
| `0x00324A84` | 135,108 B (131.9 KiB) | `6.479` bits/B | 0 |
| `0x00122244` | 129,488 B (126.5 KiB) | `3.660` bits/B | 0 |
| `0x002B6A78` | 118,264 B (115.5 KiB) | `6.206` bits/B | 8 |

- **Download Asset Map:** [`BDDE-r0-74980ab53400da28.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BDDE-r0-74980ab53400da28.asset-map.json.gz) (82,273 B (80.3 KiB))

```sh
gzip -dk BDDE-r0-74980ab53400da28.asset-map.json.gz && gbakit map verify rom.gba BDDE-r0-74980ab53400da28.asset-map.json
gbakit assets export rom.gba --asset-map BDDE-r0-74980ab53400da28.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`33` ASCII strings · `175` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `18` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `222` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003bb8`, `0x005a30`, `0x005aa0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005cb4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x28f244`, `0x31c6e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
