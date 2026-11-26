# Best Friends - Hunde & Katzen

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BHBP-r0-76345d33bbb66786.html)** · **[Save Format Map](Best-Friends-Hunde-and-Katzen-Save-map)**

- **Full Release Title:** Best Friends - Hunde & Katzen (Germany) (En,De)
- **Game Code / Family:** `BHBP` / `BHB`
- **Release Key:** `BHBP-r0-76345d33bbb66786`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BHBP-r0-76345d33bbb66786-boot.png) ![Loaded](screenshots/BHBP-r0-76345d33bbb66786-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Best Friends - Hunde & Katzen Save Map](Best-Friends-Hunde-and-Katzen-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/best-friends-hunde-and-katzen/best-friends-hunde-and-katzen.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/best-friends-hunde-and-katzen/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BHBE` (`BHBE-r0-ddf1b7ddfe58f724`, header family `BHB`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 120,192 B (117.4 KiB) (1.43%) | 466 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 26,031 B (25.4 KiB) (0.31%) | 1 |
| **Unknown** | 8,242,385 B (7.86 MiB) (98.26%) | 430 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 897 |
| **Coverage %** | **1.74%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 503 / 897 (56.08%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (465 · 120,000 B (117.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0034B4E8` | 360,448 B (352.0 KiB) | `1.617` bits/B | 1 |
| `0x003A39AC` | 360,448 B (352.0 KiB) | `1.627` bits/B | 1 |
| `0x00779BEC` | 314,816 B (307.4 KiB) | `7.115` bits/B | 0 |
| `0x00628DD0` | 307,452 B (300.2 KiB) | `1.034` bits/B | 0 |
| `0x005BE754` | 307,232 B (300.0 KiB) | `0.966` bits/B | 0 |

- **Download Asset Map:** [`BHBE-r0-ddf1b7ddfe58f724.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BHBE-r0-ddf1b7ddfe58f724.asset-map.json.gz) (54,689 B (53.4 KiB))

```sh
gzip -dk BHBE-r0-ddf1b7ddfe58f724.asset-map.json.gz && gbakit map verify rom.gba BHBE-r0-ddf1b7ddfe58f724.asset-map.json
gbakit assets export rom.gba --asset-map BHBE-r0-ddf1b7ddfe58f724.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`300` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `40` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `1` `≥200`) · `192` relative `u32` TOCs · `204` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x4de6a4` · `0x4eb7a4`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x5163c2`, `0x71695a`, `0x7186f4`, `0x71c9f0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
