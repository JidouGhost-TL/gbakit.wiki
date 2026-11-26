# Need for Speed - Underground

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BNSE-r0-53817aec76a623dc.html)**

- **Full Release Title:** Need for Speed - Underground (USA, Europe) (En,Fr,De,It)
- **Game Code / Family:** `BNSE` / `BNS`
- **Release Key:** `BNSE-r0-53817aec76a623dc`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BNSE-r0-53817aec76a623dc-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** All Cars / Unlimited Nitro Combo
- **Button Sequence:** `L, R, L, R, DOWN, UP, A, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02008000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Engine rev audio chime and all circuit cars unlocked in garage

```sh
gbakit cheat verify BNSE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BNSE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BNSE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 65,152 B (63.6 KiB) (0.78%) | 576 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 75,623 B (73.9 KiB) (0.90%) | 1 |
| **Unknown** | 8,247,833 B (7.87 MiB) (98.32%) | 505 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,082 |
| **Coverage %** | **1.68%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 589 / 1,082 (54.44%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (575 · 64,960 B (63.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0069F42C` | 1,369,197 B (1.31 MiB) | `7.262` bits/B | 0 |
| `0x001D7608` | 1,114,208 B (1.06 MiB) | `6.512` bits/B | 0 |
| `0x0054C964` | 630,156 B (615.4 KiB) | `3.737` bits/B | 0 |
| `0x000EEAAC` | 625,092 B (610.4 KiB) | `6.041` bits/B | 0 |
| `0x0005C8E8` | 409,376 B (399.8 KiB) | `6.916` bits/B | 0 |

- **Download Asset Map:** [`BNSE-r0-53817aec76a623dc.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BNSE-r0-53817aec76a623dc.asset-map.json.gz) (70,128 B (68.5 KiB))

```sh
gzip -dk BNSE-r0-53817aec76a623dc.asset-map.json.gz && gbakit map verify rom.gba BNSE-r0-53817aec76a623dc.asset-map.json
gbakit assets export rom.gba --asset-map BNSE-r0-53817aec76a623dc.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`111` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `2` `≥200`) · `12` relative `u32` TOCs · `170` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0254f8`, `0x025640`, `0x0256e8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x026410`, `0x0264a8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f0c0c`, `0x0f0f2c`, `0x0f11ac`, `0x0f14cc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
