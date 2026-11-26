# Futari wa Pretty Cure Max Heart - Maji Maji! Fight de IN Janai

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFMJ-r0-ab1c6fa440948890.html)**

- **Full Release Title:** Futari wa Pretty Cure Max Heart - Maji Maji! Fight de IN Janai (Japan)
- **Game Code / Family:** `BFMJ` / `BFM`
- **Release Key:** `BFMJ-r0-ab1c6fa440948890`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BFMJ-r0-ab1c6fa440948890-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x084d40cc)
- **Button Sequence:** `RIGHT, START, SELECT, R, L, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030000F4` · **ROM Table Address:** `0x084d40cc`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BFMJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BFMJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BFMJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1033` · RLE (`0x30`): `0` · Compressed Pointer Tables: `33` · SDK Save Tags: `EEPROM_V124`, `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 7,860,820 B (7.50 MiB) (93.71%) | 139 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 527,788 B (515.4 KiB) (6.29%) | 135 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 274 |
| **Coverage %** | **93.71%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 142 / 274 (51.82%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 7,851,516 B (7.49 MiB)) · `gfx.gba-palette` (136 · 6,752 B (6.6 KiB)) · `audio.m4a-song-table` (1 · 2,360 B (2.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0000802C` | 165,332 B (161.5 KiB) | `6.704` bits/B | 2 |
| `0x00050064` | 61,092 B (59.7 KiB) | `1.515` bits/B | 0 |
| `0x00033298` | 51,808 B (50.6 KiB) | `6.742` bits/B | 0 |
| `0x0006E250` | 36,040 B (35.2 KiB) | `0.692` bits/B | 0 |
| `0x00040D10` | 33,276 B (32.5 KiB) | `5.807` bits/B | 0 |

- **Download Asset Map:** [`BFMJ-r0-ab1c6fa440948890.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BFMJ-r0-ab1c6fa440948890.asset-map.json.gz) (16,744 B (16.4 KiB))

```sh
gzip -dk BFMJ-r0-ab1c6fa440948890.asset-map.json.gz && gbakit map verify rom.gba BFMJ-r0-ab1c6fa440948890.asset-map.json
gbakit assets export rom.gba --asset-map BFMJ-r0-ab1c6fa440948890.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`12` ASCII strings · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `9` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `2` `≥200`) · `3` relative `u32` TOCs · `196` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003cc8`, `0x011f4c`, `0x011fd0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x012360`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x148d7a`, `0x1e3696`, `0x1e7f1a`, `0x3992e4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
