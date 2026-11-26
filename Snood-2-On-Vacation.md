# Snood 2 - On Vacation

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2VE-r0-9ecbd9309c159671.html)**

- **Full Release Title:** Snood 2 - On Vacation (USA)
- **Game Code / Family:** `B2VE` / `B2V`
- **Release Key:** `B2VE-r0-9ecbd9309c159671`
- **Engine / SDK Community:** `comm-026`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B2VE-r0-9ecbd9309c159671-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0809129c)
- **Button Sequence:** `LEFT, A, DOWN, B, UP, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03001F00` · **ROM Table Address:** `0x0809129c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B2VE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 120,640 B (117.8 KiB) (2.88%) | 510 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 214,892 B (209.9 KiB) (5.12%) | 1 |
| **Unknown** | 3,858,772 B (3.68 MiB) (92.00%) | 424 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 935 |
| **Coverage %** | **8.00%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 560 / 935 (59.89%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (509 · 120,448 B (117.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00224BC8` | 1,118,208 B (1.07 MiB) | `5.004` bits/B | 8 |
| `0x000F1A20` | 582,596 B (568.9 KiB) | `3.560` bits/B | 0 |
| `0x0001218C` | 457,500 B (446.8 KiB) | `6.604` bits/B | 0 |
| `0x00335DC8` | 229,376 B (224.0 KiB) | `5.558` bits/B | 1 |
| `0x0009357C` | 183,680 B (179.4 KiB) | `4.566` bits/B | 0 |

- **Download Asset Map:** [`B2VE-r0-9ecbd9309c159671.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B2VE-r0-9ecbd9309c159671.asset-map.json.gz) (58,016 B (56.7 KiB))

```sh
gzip -dk B2VE-r0-9ecbd9309c159671.asset-map.json.gz && gbakit map verify rom.gba B2VE-r0-9ecbd9309c159671.asset-map.json
gbakit assets export rom.gba --asset-map B2VE-r0-9ecbd9309c159671.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`35` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `0` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `1` `≥200`) · `2` relative `u32` TOCs · `200` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter password`, `password`, `contraseña`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00f4e4`, `0x00f674`, `0x00f838` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00f830`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
