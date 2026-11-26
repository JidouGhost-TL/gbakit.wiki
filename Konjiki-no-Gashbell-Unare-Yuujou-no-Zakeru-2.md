# Konjiki no Gashbell!! - Unare! Yuujou no Zakeru 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BGYJ-r0-039b57b95f60928c.html)**

- **Full Release Title:** Konjiki no Gashbell!! - Unare! Yuujou no Zakeru 2 (Japan)
- **Game Code / Family:** `BGYJ` / `BGY`
- **Release Key:** `BGYJ-r0-039b57b95f60928c`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BGYJ-r0-039b57b95f60928c-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x087d4fd4)
- **Button Sequence:** `UP, LEFT, RIGHT, DOWN, L, UP, LEFT, UP, DOWN, R, LEFT, UP, RIGHT, DOWN, L`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x020176A7` · **ROM Table Address:** `0x087d4fd4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BGYJ
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BGYJ` (`BGYJ-r1-4b7723375a4268f0`, header family `BGY`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 246,880 B (241.1 KiB) (1.47%) | 3,861 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 165,172 B (161.3 KiB) (0.98%) | 1 |
| **Unknown** | 16,365,164 B (15.61 MiB) (97.54%) | 2,681 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 6,543 |
| **Coverage %** | **2.46%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 4,480 / 6,543 (68.47%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (3,859 · 238,688 B (233.1 KiB)) · `audio.m4a-song-table` (1 · 8,000 B (7.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00573424` | 9,107,624 B (8.69 MiB) | `6.407` bits/B | 1 |
| `0x00E24C0C` | 1,781,440 B (1.70 MiB) | `6.941` bits/B | 8 |
| `0x00084CA0` | 58,888 B (57.5 KiB) | `6.651` bits/B | 0 |
| `0x00064E88` | 55,840 B (54.5 KiB) | `6.299` bits/B | 0 |
| `0x00056F34` | 49,056 B (47.9 KiB) | `6.287` bits/B | 0 |

- **Download Asset Map:** [`BGYJ-r1-4b7723375a4268f0.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BGYJ-r1-4b7723375a4268f0.asset-map.json.gz) (326,483 B (318.8 KiB))

```sh
gzip -dk BGYJ-r1-4b7723375a4268f0.asset-map.json.gz && gbakit map verify rom.gba BGYJ-r1-4b7723375a4268f0.asset-map.json
gbakit assets export rom.gba --asset-map BGYJ-r1-4b7723375a4268f0.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`99` ASCII strings · `9` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `80` ROM pointer tables (`≥32` entries, `2` `≥200`) · `38` relative `u32` TOCs · `296` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0244b0`, `0x024644`, `0x024678` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x024914`, `0x08efe8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0xc4ae8e`, `0xc87c04`, `0xc8d5b6`, `0xd0fe20`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
