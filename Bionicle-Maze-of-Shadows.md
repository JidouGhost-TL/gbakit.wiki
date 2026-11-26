# Bionicle - Maze of Shadows

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BILE-r0-392489956f8d64f6.html)**

- **Full Release Title:** Bionicle - Maze of Shadows (USA)
- **Game Code / Family:** `BILE` / `BIL`
- **Release Key:** `BILE-r0-392489956f8d64f6`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BILE-r0-392489956f8d64f6-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x084531c0)
- **Button Sequence:** `RIGHT, B, SELECT, START, A, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03007BB8` · **ROM Table Address:** `0x084531c0`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BILE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BILE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BILE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 673,531 B (657.7 KiB) (8.03%) | 1,505 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 97,696 B (95.4 KiB) (1.16%) | 1 |
| **Unknown** | 7,617,381 B (7.26 MiB) (90.81%) | 972 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,478 |
| **Coverage %** | **9.19%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,698 / 2,478 (68.52%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,457 · 337,024 B (329.1 KiB)) · `audio.logik-sample` (45 · 334,800 B (327.0 KiB)) · `compress.bios-huffman` (1 · 836 B) · `compress.bios-lz77` (1 · 679 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00604624` | 1,981,500 B (1.89 MiB) | `6.794` bits/B | 0 |
| `0x0028D074` | 405,732 B (396.2 KiB) | `6.863` bits/B | 0 |
| `0x0032AA28` | 188,680 B (184.3 KiB) | `6.769` bits/B | 0 |
| `0x002FD358` | 185,552 B (181.2 KiB) | `6.799` bits/B | 0 |
| `0x0023D9C0` | 170,488 B (166.5 KiB) | `6.563` bits/B | 0 |

- **Download Asset Map:** [`BILE-r0-392489956f8d64f6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BILE-r0-392489956f8d64f6.asset-map.json.gz) (147,845 B (144.4 KiB))

```sh
gzip -dk BILE-r0-392489956f8d64f6.asset-map.json.gz && gbakit map verify rom.gba BILE-r0-392489956f8d64f6.asset-map.json
gbakit assets export rom.gba --asset-map BILE-r0-392489956f8d64f6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`1,185` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `7` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `69` ROM pointer tables (`≥32` entries, `2` `≥200`) · `102` relative `u32` TOCs · `266` OAM metasprite hits · FourCC archives: `GBAMOD30`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x047a48`, `0x047cbc`, `0x048460` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x047e4c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06dc68`, `0x0965ce`, `0x10ae8e`, `0x127054`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
