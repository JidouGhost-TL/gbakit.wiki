# From TV Animation One Piece - Nanatsu-jima no Daihihou

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AO7J-r0-277abf0f3145430f.html)**

- **Full Release Title:** From TV Animation One Piece - Nanatsu-jima no Daihihou (Japan)
- **Game Code / Family:** `AO7J` / `AO7`
- **Release Key:** `AO7J-r0-277abf0f3145430f`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AO7J-r0-277abf0f3145430f-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080c612c)
- **Button Sequence:** `RIGHT, A, LEFT, START, R, SELECT, UP, B, DOWN, A, B, SELECT, START`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000B18` · **ROM Table Address:** `0x080c612c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AO7J
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AO7J_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AO7J_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 87,441 B (85.4 KiB) (1.04%) | 714 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 31,740 B (31.0 KiB) (0.38%) | 1 |
| **Unknown** | 8,269,427 B (7.89 MiB) (98.58%) | 664 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,379 |
| **Coverage %** | **1.42%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 755 / 1,379 (54.75%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (644 · 47,968 B (46.8 KiB)) · `compress.bios-lz77` (67 · 33,579 B (32.8 KiB)) · `compress.bios-huffman` (1 · 4,254 B (4.2 KiB)) · `audio.m4a-song-table` (1 · 1,448 B (1.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00313F28` | 1,180,956 B (1.13 MiB) | `6.734` bits/B | 0 |
| `0x006669B8` | 562,760 B (549.6 KiB) | `6.200` bits/B | 0 |
| `0x0058F770` | 471,792 B (460.7 KiB) | `7.343` bits/B | 0 |
| `0x002A1F50` | 279,992 B (273.4 KiB) | `7.256` bits/B | 0 |
| `0x00604060` | 272,492 B (266.1 KiB) | `6.832` bits/B | 0 |

- **Download Asset Map:** [`AO7J-r0-277abf0f3145430f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AO7J-r0-277abf0f3145430f.asset-map.json.gz) (77,452 B (75.6 KiB))

```sh
gzip -dk AO7J-r0-277abf0f3145430f.asset-map.json.gz && gbakit map verify rom.gba AO7J-r0-277abf0f3145430f.asset-map.json
gbakit assets export rom.gba --asset-map AO7J-r0-277abf0f3145430f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`1` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `3` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `27` ROM pointer tables (`≥32` entries, `3` `≥200`) · `151` relative `u32` TOCs · `209` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Static Password Lookup Table (`static_password_table`)
- **Static Password Table(s):** `0xbe310`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0432c4`, `0x0432fc`, `0x043438` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x04383c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x14db12`, `0x1847c6`, `0x18b36e`, `0x1ac8e2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
