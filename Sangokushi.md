# Sangokushi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASXJ-r0-6cbbb79a51d6b886.html)**

- **Full Release Title:** Sangokushi (Japan)
- **Game Code / Family:** `ASXJ` / `ASX`
- **Release Key:** `ASXJ-r0-6cbbb79a51d6b886`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ASXJ-r0-6cbbb79a51d6b886-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x081e1720)
- **Button Sequence:** `START, RIGHT, LEFT, UP, RIGHT, LEFT, LEFT, UP, START, START, RIGHT, LEFT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x0300007A` · **ROM Table Address:** `0x081e1720`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ASXJ
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V126`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 88,984 B (86.9 KiB) (1.06%) | 1,051 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,380,708 B (3.22 MiB) (40.30%) | 1 |
| **Unknown** | 4,918,916 B (4.69 MiB) (58.64%) | 986 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,038 |
| **Coverage %** | **41.36%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,083 / 2,038 (53.14%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,049 · 88,288 B (86.2 KiB)) · `audio.m4a-song-table` (1 · 504 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00016458` | 395,960 B (386.7 KiB) | `6.218` bits/B | 1 |
| `0x0044B350` | 242,904 B (237.2 KiB) | `7.755` bits/B | 0 |
| `0x00108224` | 234,912 B (229.4 KiB) | `6.354` bits/B | 0 |
| `0x0017FC28` | 189,356 B (184.9 KiB) | `6.963` bits/B | 0 |
| `0x0049955C` | 183,760 B (179.5 KiB) | `7.460` bits/B | 0 |

- **Download Asset Map:** [`ASXJ-r0-6cbbb79a51d6b886.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ASXJ-r0-6cbbb79a51d6b886.asset-map.json.gz) (123,493 B (120.6 KiB))

```sh
gzip -dk ASXJ-r0-6cbbb79a51d6b886.asset-map.json.gz && gbakit map verify rom.gba ASXJ-r0-6cbbb79a51d6b886.asset-map.json
gbakit assets export rom.gba --asset-map ASXJ-r0-6cbbb79a51d6b886.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`4` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `5` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `2` `≥200`) · `18` relative `u32` TOCs · `153` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x141878`, `0x151dd6`, `0x153c8a`, `0x154428`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
