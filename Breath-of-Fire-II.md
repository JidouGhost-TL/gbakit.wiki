# Breath of Fire II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AB2E-r0-ea3b2e4c8d0d8bc9.html)**

- **Full Release Title:** Breath of Fire II (USA)
- **Game Code / Family:** `AB2E` / `AB2`
- **Release Key:** `AB2E-r0-ea3b2e4c8d0d8bc9`
- **Engine / SDK Community:** `comm-067`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AB2E-r0-ea3b2e4c8d0d8bc9-boot.png) ![Live VRAM Tiles](screenshots/AB2E-r0-ea3b2e4c8d0d8bc9-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Bonus Sound Test & Character Art Gallery Unlock
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, SELECT, START`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000100`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Sound chime and bonus sound test unlocked in VRAM & RAM

```sh
gbakit cheat verify AB2E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AB2E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AB2E_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `23` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `1639` non-zero tiles · `12` active palettes · VRAM ROM matches: `53/221` · PRAM ROM matches: `1/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 425,321 B (415.4 KiB) (10.14%) | 1,094 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 97,133 B (94.9 KiB) (2.32%) | 1 |
| **Unknown** | 3,671,850 B (3.50 MiB) (87.54%) | 1,045 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,140 |
| **Coverage %** | **12.46%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,141 / 2,140 (53.32%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (22 · 323,413 B (315.8 KiB)) · `gfx.gba-palette` (1,067 · 75,904 B (74.1 KiB)) · `compress.bios-huffman` (3 · 20,500 B (20.0 KiB)) · `audio.m4a-song-table` (1 · 5,312 B (5.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002D69D4` | 426,904 B (416.9 KiB) | `5.632` bits/B | 0 |
| `0x000CFD50` | 197,352 B (192.7 KiB) | `7.136` bits/B | 8 |
| `0x001D083C` | 194,500 B (189.9 KiB) | `6.508` bits/B | 0 |
| `0x002AFE44` | 138,096 B (134.9 KiB) | `6.216` bits/B | 0 |
| `0x0021EBC0` | 124,804 B (121.9 KiB) | `7.270` bits/B | 0 |

- **Download Asset Map:** [`AB2E-r0-ea3b2e4c8d0d8bc9.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AB2E-r0-ea3b2e4c8d0d8bc9.asset-map.json.gz) (126,129 B (123.2 KiB))

```sh
gzip -dk AB2E-r0-ea3b2e4c8d0d8bc9.asset-map.json.gz && gbakit map verify rom.gba AB2E-r0-ea3b2e4c8d0d8bc9.asset-map.json
gbakit assets export rom.gba --asset-map AB2E-r0-ea3b2e4c8d0d8bc9.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) · custom 1-byte charmap (base 'A' = 0x48) (`91` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `81` ROM pointer tables (`≥32` entries, `12` `≥200`) · `0` relative `u32` TOCs · `151` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x083464`, `0x0836dc`, `0x0837a8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0836d4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x138ec8`, `0x13a674`, `0x18d998`, `0x22e0aa`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
