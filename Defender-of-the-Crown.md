# Defender of the Crown

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADHE-r0-c4b3748c30e2a9a8.html)**

- **Full Release Title:** Defender of the Crown (USA)
- **Game Code / Family:** `ADHE` / `ADH`
- **Release Key:** `ADHE-r0-c4b3748c30e2a9a8`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ADHE-r0-c4b3748c30e2a9a8-boot.png) ![Loaded](screenshots/ADHE-r0-c4b3748c30e2a9a8-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08089594)
- **Button Sequence:** `A, RIGHT, LEFT, START, B, B`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03007D9C` · **ROM Table Address:** `0x08089594`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ADHE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `4` · RLE (`0x30`): `1` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 108,688 B (106.1 KiB) (2.59%) | 484 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 15,919 B (15.5 KiB) (0.38%) | 1 |
| **Unknown** | 4,069,697 B (3.88 MiB) (97.03%) | 444 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 929 |
| **Coverage %** | **2.97%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 516 / 929 (55.54%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (475 · 71,840 B (70.2 KiB)) · `compress.bios-lz77` (3 · 33,026 B (32.3 KiB)) · `compress.bios-rle` (4 · 3,078 B (3.0 KiB)) · `audio.m4a-song-table` (1 · 552 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003A4398` | 320,300 B (312.8 KiB) | `6.492` bits/B | 0 |
| `0x00200140` | 260,524 B (254.4 KiB) | `5.333` bits/B | 0 |
| `0x00313A54` | 202,380 B (197.6 KiB) | `6.236` bits/B | 0 |
| `0x002EEAD8` | 151,388 B (147.8 KiB) | `6.288` bits/B | 2 |
| `0x001B3FE8` | 131,712 B (128.6 KiB) | `0.977` bits/B | 0 |

- **Download Asset Map:** [`ADHE-r0-c4b3748c30e2a9a8.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ADHE-r0-c4b3748c30e2a9a8.asset-map.json.gz) (56,405 B (55.1 KiB))

```sh
gzip -dk ADHE-r0-c4b3748c30e2a9a8.asset-map.json.gz && gbakit map verify rom.gba ADHE-r0-c4b3748c30e2a9a8.asset-map.json
gbakit assets export rom.gba --asset-map ADHE-r0-c4b3748c30e2a9a8.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`219` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `1` `≥200`) · `30` relative `u32` TOCs · `452` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3a27b2`, `0x3adb16`, `0x3b4620`, `0x3ca8be`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
