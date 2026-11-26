# Dragon Ball Z - The Legacy of Goku

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALGE-r0-3ba9919e26704b0f.html)**

- **Full Release Title:** Dragon Ball Z - The Legacy of Goku (USA)
- **Game Code / Family:** `ALGE` / `ALG`
- **Release Key:** `ALGE-r0-3ba9919e26704b0f`
- **Engine / SDK Community:** `comm-024`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ALGE-r0-3ba9919e26704b0f-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Invincibility / Max Ki Energy Combo
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02001814`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Dragon Ball power-up sound chime and Goku invincibility aura active

```sh
gbakit cheat verify ALGE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ALGE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ALGE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `14` · RLE (`0x30`): `3` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,764,535 B (1.68 MiB) (21.03%) | 1,496 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 367,592 B (359.0 KiB) (4.38%) | 1 |
| **Unknown** | 6,256,481 B (5.97 MiB) (74.58%) | 1,340 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,837 |
| **Coverage %** | **25.42%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,593 / 2,837 (56.15%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (169 · 1,419,424 B (1.35 MiB)) · `gfx.gba-palette` (1,308 · 316,896 B (309.5 KiB)) · `compress.bios-lz77` (14 · 15,294 B (14.9 KiB)) · `compress.bios-rle` (4 · 12,729 B (12.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002F4454` | 703,676 B (687.2 KiB) | `7.249` bits/B | 0 |
| `0x00460124` | 407,856 B (398.3 KiB) | `7.365` bits/B | 0 |
| `0x004F5248` | 284,576 B (277.9 KiB) | `7.405` bits/B | 0 |
| `0x003D02E0` | 261,608 B (255.5 KiB) | `7.011` bits/B | 0 |
| `0x00221D40` | 216,372 B (211.3 KiB) | `6.907` bits/B | 0 |

- **Download Asset Map:** [`ALGE-r0-3ba9919e26704b0f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ALGE-r0-3ba9919e26704b0f.asset-map.json.gz) (163,062 B (159.2 KiB))

```sh
gzip -dk ALGE-r0-3ba9919e26704b0f.asset-map.json.gz && gbakit map verify rom.gba ALGE-r0-3ba9919e26704b0f.asset-map.json
gbakit assets export rom.gba --asset-map ALGE-r0-3ba9919e26704b0f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`640` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `3` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `31` ROM pointer tables (`≥32` entries, `3` `≥200`) · `2` relative `u32` TOCs · `339` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x173240`, `0x1841bc`, `0x184a22`, `0x184df0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
