# Planet Monsters

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APME-r0-2637b182f8db3bfd.html)**

- **Full Release Title:** Planet Monsters (USA) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `APME` / `APM`
- **Release Key:** `APME-r0-2637b182f8db3bfd`
- **Engine / SDK Community:** `comm-020`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/APME-r0-2637b182f8db3bfd-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08064a70)
- **Button Sequence:** `START, A, B, SELECT, RIGHT, LEFT, UP, DOWN, R, L`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x02004708` · **ROM Table Address:** `0x08064a70`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify APME
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 104,375 B (101.9 KiB) (2.49%) | 231 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 780,760 B (762.5 KiB) (18.61%) | 1 |
| **Unknown** | 3,309,169 B (3.16 MiB) (78.90%) | 221 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 453 |
| **Coverage %** | **21.10%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 228 / 453 (50.33%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (4 · 69,591 B (68.0 KiB)) · `gfx.gba-palette` (226 · 34,592 B (33.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0014BB20` | 740,592 B (723.2 KiB) | `3.570` bits/B | 0 |
| `0x00290128` | 528,472 B (516.1 KiB) | `3.543` bits/B | 0 |
| `0x0023F7E9` | 204,973 B (200.2 KiB) | `2.986` bits/B | 0 |
| `0x000B07FC` | 199,452 B (194.8 KiB) | `6.824` bits/B | 0 |
| `0x00311380` | 197,288 B (192.7 KiB) | `3.879` bits/B | 0 |

- **Download Asset Map:** [`APME-r0-2637b182f8db3bfd.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/APME-r0-2637b182f8db3bfd.asset-map.json.gz) (28,803 B (28.1 KiB))

```sh
gzip -dk APME-r0-2637b182f8db3bfd.asset-map.json.gz && gbakit map verify rom.gba APME-r0-2637b182f8db3bfd.asset-map.json
gbakit assets export rom.gba --asset-map APME-r0-2637b182f8db3bfd.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`10` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `7` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `3` `≥200`) · `10` relative `u32` TOCs · `281` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `contrasena`, `kennwort`, `mot de passe`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x012de8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x009964`, `0x00dfb4`, `0x012db4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
