# Kong - The Animated Series

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKQE-r0-594254b0d11ed798.html)**

- **Full Release Title:** Kong - The Animated Series (USA) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AKQE` / `AKQ`
- **Release Key:** `AKQE-r0-594254b0d11ed798`
- **Engine / SDK Community:** `comm-020`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AKQE-r0-594254b0d11ed798-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0802819c)
- **Button Sequence:** `START, A, B, SELECT, RIGHT, LEFT, UP, DOWN, R, L`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03002A14` · **ROM Table Address:** `0x0802819c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AKQE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `172` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 207,563 B (202.7 KiB) (2.47%) | 435 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 129,755 B (126.7 KiB) (1.55%) | 1 |
| **Unknown** | 8,051,290 B (7.68 MiB) (95.98%) | 426 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 862 |
| **Coverage %** | **4.02%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 432 / 862 (50.12%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (428 · 115,936 B (113.2 KiB)) · `audio.krawall-sample` (6 · 91,435 B (89.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006D88A5` | 295,013 B (288.1 KiB) | `3.520` bits/B | 0 |
| `0x006760C5` | 265,007 B (258.8 KiB) | `2.166` bits/B | 0 |
| `0x0007F9EC` | 263,700 B (257.5 KiB) | `4.279` bits/B | 0 |
| `0x00630880` | 260,132 B (254.0 KiB) | `2.995` bits/B | 0 |
| `0x00230A20` | 242,908 B (237.2 KiB) | `4.061` bits/B | 0 |

- **Download Asset Map:** [`AKQE-r0-594254b0d11ed798.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AKQE-r0-594254b0d11ed798.asset-map.json.gz) (52,487 B (51.3 KiB))

```sh
gzip -dk AKQE-r0-594254b0d11ed798.asset-map.json.gz && gbakit map verify rom.gba AKQE-r0-594254b0d11ed798.asset-map.json
gbakit assets export rom.gba --asset-map AKQE-r0-594254b0d11ed798.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`783` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `1` `≥200`) · `76` relative `u32` TOCs · `445` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `contraseña`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x025b1a`, `0x2682b6`, `0x59d74c`, `0x5a40e4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
