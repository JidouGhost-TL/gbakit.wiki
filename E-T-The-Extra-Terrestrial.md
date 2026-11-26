# E.T. - The Extra-Terrestrial

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AETE-r0-c8617e08bf188f2f.html)**

- **Full Release Title:** E.T. - The Extra-Terrestrial (USA)
- **Game Code / Family:** `AETE` / `AET`
- **Release Key:** `AETE-r0-c8617e08bf188f2f`
- **Engine / SDK Community:** `comm-072`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AETE-r0-c8617e08bf188f2f-boot.png) ![Live VRAM Tiles](screenshots/AETE-r0-c8617e08bf188f2f-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08022670)
- **Button Sequence:** `RIGHT, A, LEFT, A, UP, B`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x030012CC` · **ROM Table Address:** `0x08022670`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AETE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `1200` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/150` · PRAM ROM matches: `2/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 802,454 B (783.6 KiB) (19.13%) | 331 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 105,992 B (103.5 KiB) (2.53%) | 1 |
| **Unknown** | 3,285,858 B (3.13 MiB) (78.34%) | 239 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 571 |
| **Coverage %** | **21.66%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 333 / 571 (58.32%) | — |

- **Top Identified Formats:** `studio.riff-scr` (66 · 727,094 B (710.1 KiB)) · `gfx.gba-palette` (264 · 75,168 B (73.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001BDD7C` | 453,700 B (443.1 KiB) | `7.574` bits/B | 0 |
| `0x0026EB20` | 286,328 B (279.6 KiB) | `7.604` bits/B | 0 |
| `0x0022C9E0` | 246,484 B (240.7 KiB) | `7.621` bits/B | 0 |
| `0x0012C1D8` | 192,312 B (187.8 KiB) | `6.565` bits/B | 0 |
| `0x00100820` | 166,296 B (162.4 KiB) | `3.524` bits/B | 0 |

- **Download Asset Map:** [`AETE-r0-c8617e08bf188f2f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AETE-r0-c8617e08bf188f2f.asset-map.json.gz) (37,243 B (36.4 KiB))

```sh
gzip -dk AETE-r0-c8617e08bf188f2f.asset-map.json.gz && gbakit map verify rom.gba AETE-r0-c8617e08bf188f2f.asset-map.json
gbakit assets export rom.gba --asset-map AETE-r0-c8617e08bf188f2f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`119` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `166` OAM metasprite hits · FourCC archives: `RIFF`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x19dce2`, `0x232506`, `0x376dca`, `0x37cba4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
