# Casper

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ACSE-r0-e2ebcfd920ba8058.html)**

- **Full Release Title:** Casper (USA) (En,Fr,Es)
- **Game Code / Family:** `ACSE` / `ACS`
- **Release Key:** `ACSE-r0-e2ebcfd920ba8058`
- **Engine / SDK Community:** `comm-020`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ACSE-r0-e2ebcfd920ba8058-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x081019b6)
- **Button Sequence:** `START, A, B, SELECT, RIGHT, LEFT, UP, DOWN, R, L`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x02001008` · **ROM Table Address:** `0x081019b6`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ACSE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `32` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 32,416 B (31.7 KiB) (0.77%) | 153 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 32,144 B (31.4 KiB) (0.77%) | 1 |
| **Unknown** | 4,129,744 B (3.94 MiB) (98.46%) | 144 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 298 |
| **Coverage %** | **1.54%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 156 / 298 (52.35%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (152 · 32,224 B (31.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003297B0` | 846,528 B (826.7 KiB) | `3.529` bits/B | 0 |
| `0x00027838` | 466,264 B (455.3 KiB) | `5.913` bits/B | 0 |
| `0x002803E8` | 396,540 B (387.2 KiB) | `3.164` bits/B | 0 |
| `0x000A7838` | 350,428 B (342.2 KiB) | `5.423` bits/B | 0 |
| `0x001E2B2C` | 284,440 B (277.8 KiB) | `3.877` bits/B | 0 |

- **Download Asset Map:** [`ACSE-r0-e2ebcfd920ba8058.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ACSE-r0-e2ebcfd920ba8058.asset-map.json.gz) (20,002 B (19.5 KiB))

```sh
gzip -dk ACSE-r0-e2ebcfd920ba8058.asset-map.json.gz && gbakit map verify rom.gba ACSE-r0-e2ebcfd920ba8058.asset-map.json
gbakit assets export rom.gba --asset-map ACSE-r0-e2ebcfd920ba8058.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`29` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `3` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `38` ROM pointer tables (`≥32` entries, `1` `≥200`) · `6` relative `u32` TOCs · `484` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07e964`, `0x0fd232`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
