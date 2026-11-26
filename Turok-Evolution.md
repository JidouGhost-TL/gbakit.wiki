# Turok - Evolution

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AT4E-r0-34108df5039a2989.html)**

- **Full Release Title:** Turok - Evolution (USA)
- **Game Code / Family:** `AT4E` / `AT4`
- **Release Key:** `AT4E-r0-34108df5039a2989`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AT4E-r0-34108df5039a2989-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x085b6260)
- **Button Sequence:** `A, DOWN, UP, LEFT, RIGHT, START, SELECT, B, A, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030000F8` · **ROM Table Address:** `0x085b6260`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AT4E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AT4E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AT4E_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `6` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,963,019 B (1.87 MiB) (23.40%) | 1,410 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 377,240 B (368.4 KiB) (4.50%) | 1 |
| **Unknown** | 6,048,349 B (5.77 MiB) (72.10%) | 1,379 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,790 |
| **Coverage %** | **27.90%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,332 / 2,790 (47.74%) | — |

- **Top Identified Formats:** `audio.konami-sample` (168 · 1,596,545 B (1.52 MiB)) · `gfx.gba-palette` (1,238 · 269,536 B (263.2 KiB)) · `compress.bios-huffman` (3 · 96,746 B (94.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0045ADB4` | 1,326,576 B (1.27 MiB) | `7.997` bits/B | 0 |
| `0x00310570` | 152,960 B (149.4 KiB) | `3.074` bits/B | 0 |
| `0x003D94B0` | 119,712 B (116.9 KiB) | `3.621` bits/B | 0 |
| `0x005E354C` | 117,428 B (114.7 KiB) | `3.674` bits/B | 0 |
| `0x00118430` | 103,132 B (100.7 KiB) | `3.076` bits/B | 0 |

- **Download Asset Map:** [`AT4E-r0-34108df5039a2989.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AT4E-r0-34108df5039a2989.asset-map.json.gz) (153,386 B (149.8 KiB))

```sh
gzip -dk AT4E-r0-34108df5039a2989.asset-map.json.gz && gbakit map verify rom.gba AT4E-r0-34108df5039a2989.asset-map.json
gbakit assets export rom.gba --asset-map AT4E-r0-34108df5039a2989.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`225` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `0` `≥200`) · `10` relative `u32` TOCs · `196` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `mot de passe`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x030148`, `0x0303ec`, `0x0304b8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0303e4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4710b4`, `0x48e734`, `0x4ba4ba`, `0x4c62b8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
