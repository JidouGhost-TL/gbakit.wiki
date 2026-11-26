# V.I.P.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AVPP-r0-d71817446f40cf52.html)**

- **Full Release Title:** V.I.P. (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AVPP` / `AVP`
- **Release Key:** `AVPP-r0-d71817446f40cf52`
- **Engine / SDK Community:** `comm-020`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AVPP-r0-d71817446f40cf52-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08190768)
- **Button Sequence:** `START, A, B, SELECT, RIGHT, LEFT, UP, DOWN, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300261E` · **ROM Table Address:** `0x08190768`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AVPP
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AVPP_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AVPP_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `1500` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 40,096 B (39.2 KiB) (0.96%) | 228 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 77,108 B (75.3 KiB) (1.84%) | 1 |
| **Unknown** | 4,077,100 B (3.89 MiB) (97.21%) | 220 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 449 |
| **Coverage %** | **2.79%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 234 / 449 (52.12%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (227 · 39,904 B (39.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003888A8` | 412,196 B (402.5 KiB) | `5.431` bits/B | 0 |
| `0x00020E48` | 379,408 B (370.5 KiB) | `5.977` bits/B | 0 |
| `0x002FF3DC` | 346,208 B (338.1 KiB) | `5.317` bits/B | 0 |
| `0x00120400` | 331,540 B (323.8 KiB) | `4.527` bits/B | 0 |
| `0x001C272C` | 319,732 B (312.2 KiB) | `4.520` bits/B | 0 |

- **Download Asset Map:** [`AVPP-r0-d71817446f40cf52.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AVPP-r0-d71817446f40cf52.asset-map.json.gz) (27,346 B (26.7 KiB))

```sh
gzip -dk AVPP-r0-d71817446f40cf52.asset-map.json.gz && gbakit map verify rom.gba AVPP-r0-d71817446f40cf52.asset-map.json
gbakit assets export rom.gba --asset-map AVPP-r0-d71817446f40cf52.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`640` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `2` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `2` ROM pointer tables (`≥32` entries, `1` `≥200`) · `7` relative `u32` TOCs · `683` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `bad password`, `password`, `contrase%a`, `contraseña`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07d976`, `0x339a58`, `0x33aa12`, `0x3729f8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
