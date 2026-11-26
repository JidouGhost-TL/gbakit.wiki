# Mary-Kate and Ashley - Girls Night Out

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKSE-r0-14fc3326f5cbbac3.html)**

- **Full Release Title:** Mary-Kate and Ashley - Girls Night Out (USA, Europe)
- **Game Code / Family:** `AKSE` / `AKS`
- **Release Key:** `AKSE-r0-14fc3326f5cbbac3`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AKSE-r0-14fc3326f5cbbac3-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08045af0)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, A, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03001198` · **ROM Table Address:** `0x08045af0`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AKSE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AKSE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AKSE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `394` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 601,961 B (587.9 KiB) (14.35%) | 361 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 16,640 B (16.2 KiB) (0.40%) | 1 |
| **Unknown** | 3,575,703 B (3.41 MiB) (85.25%) | 326 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 688 |
| **Coverage %** | **14.75%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 282 / 688 (40.99%) | — |

- **Top Identified Formats:** `audio.konami-sample` (92 · 561,993 B (548.8 KiB)) · `gfx.gba-palette` (268 · 39,776 B (38.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00330844` | 828,132 B (808.7 KiB) | `7.203` bits/B | 0 |
| `0x00296740` | 456,640 B (445.9 KiB) | `7.060` bits/B | 0 |
| `0x00224520` | 315,008 B (307.6 KiB) | `6.672` bits/B | 0 |
| `0x00307B50` | 165,168 B (161.3 KiB) | `7.283` bits/B | 0 |
| `0x002713C0` | 142,988 B (139.6 KiB) | `7.249` bits/B | 0 |

- **Download Asset Map:** [`AKSE-r0-14fc3326f5cbbac3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AKSE-r0-14fc3326f5cbbac3.asset-map.json.gz) (44,296 B (43.3 KiB))

```sh
gzip -dk AKSE-r0-14fc3326f5cbbac3.asset-map.json.gz && gbakit map verify rom.gba AKSE-r0-14fc3326f5cbbac3.asset-map.json
gbakit assets export rom.gba --asset-map AKSE-r0-14fc3326f5cbbac3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`117` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `6` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `1` `≥200`) · `10` relative `u32` TOCs · `371` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x044910`, `0x14c81a`, `0x1da87e`, `0x1da8e6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
