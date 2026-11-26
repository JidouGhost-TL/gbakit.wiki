# International Superstar Soccer

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AISP-r0-388cecb5acc74c65.html)** · **[Save Format Map](International-Superstar-Soccer-Save-map)**

- **Full Release Title:** International Superstar Soccer (Europe)
- **Game Code / Family:** `AISP` / `AIS`
- **Release Key:** `AISP-r0-388cecb5acc74c65`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AISP-r0-388cecb5acc74c65-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0828ae0c)
- **Button Sequence:** `SELECT, START, SELECT, START, START, RIGHT, START, RIGHT, RIGHT, LEFT, RIGHT, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000AB4` · **ROM Table Address:** `0x0828ae0c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AISP
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AISP_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AISP_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[International Superstar Soccer Save Map](International-Superstar-Soccer-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/international-superstar-soccer/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 162,560 B (158.8 KiB) (1.94%) | 1,070 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 24,348 B (23.8 KiB) (0.29%) | 1 |
| **Unknown** | 8,201,700 B (7.82 MiB) (97.77%) | 835 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,906 |
| **Coverage %** | **2.23%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,147 / 1,906 (60.18%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,069 · 162,368 B (158.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002A5608` | 5,589,724 B (5.33 MiB) | `7.069` bits/B | 0 |
| `0x0006E240` | 127,360 B (124.4 KiB) | `0.289` bits/B | 0 |
| `0x00032228` | 120,536 B (117.7 KiB) | `6.299` bits/B | 0 |
| `0x0019C110` | 61,952 B (60.5 KiB) | `4.536` bits/B | 1 |
| `0x000D2B60` | 57,008 B (55.7 KiB) | `3.801` bits/B | 0 |

- **Download Asset Map:** [`AISP-r0-388cecb5acc74c65.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AISP-r0-388cecb5acc74c65.asset-map.json.gz) (121,610 B (118.8 KiB))

```sh
gzip -dk AISP-r0-388cecb5acc74c65.asset-map.json.gz && gbakit map verify rom.gba AISP-r0-388cecb5acc74c65.asset-map.json
gbakit assets export rom.gba --asset-map AISP-r0-388cecb5acc74c65.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `55` ROM pointer tables (`≥32` entries, `5` `≥200`) · `15` relative `u32` TOCs · `151` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00031c`, `0x000398`, `0x0003c0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0006c4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x487a94`, `0x49eb70`, `0x55c306`, `0x565cba`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
