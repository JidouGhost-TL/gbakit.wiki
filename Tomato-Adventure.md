# Tomato Adventure

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGLJ-r0-0d44380a3eed065b.html)**

- **Full Release Title:** Tomato Adventure (Japan)
- **Game Code / Family:** `AGLJ` / `AGL`
- **Release Key:** `AGLJ-r0-0d44380a3eed065b`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AGLJ-r0-0d44380a3eed065b-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08454b9c)
- **Button Sequence:** `A, SELECT, B, SELECT, A, SELECT, B, SELECT, A, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03005086` · **ROM Table Address:** `0x08454b9c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AGLJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AGLJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AGLJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `622` · RLE (`0x30`): `364` · Compressed Pointer Tables: `10` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,645,079 B (1.57 MiB) (19.61%) | 2,240 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,788,692 B (1.71 MiB) (21.32%) | 1 |
| **Unknown** | 4,954,837 B (4.73 MiB) (59.07%) | 2,125 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,366 |
| **Coverage %** | **40.93%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,293 / 4,366 (52.52%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (162 · 1,023,001 B (999.0 KiB)) · `gfx.gba-palette` (2,073 · 564,096 B (550.9 KiB)) · `compress.bios-huffman` (3 · 55,838 B (54.5 KiB)) · `audio.m4a-song-table` (1 · 1,952 B (1.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004B1944` | 1,678,248 B (1.60 MiB) | `6.923` bits/B | 8 |
| `0x00442F20` | 451,204 B (440.6 KiB) | `5.273` bits/B | 0 |
| `0x00255EFE` | 96,058 B (93.8 KiB) | `5.765` bits/B | 0 |
| `0x0000577C` | 75,088 B (73.3 KiB) | `6.312` bits/B | 0 |
| `0x003103D8` | 64,552 B (63.0 KiB) | `2.257` bits/B | 0 |

- **Download Asset Map:** [`AGLJ-r0-0d44380a3eed065b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AGLJ-r0-0d44380a3eed065b.asset-map.json.gz) (264,308 B (258.1 KiB))

```sh
gzip -dk AGLJ-r0-0d44380a3eed065b.asset-map.json.gz && gbakit map verify rom.gba AGLJ-r0-0d44380a3eed065b.asset-map.json
gbakit assets export rom.gba --asset-map AGLJ-r0-0d44380a3eed065b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`52` ASCII strings · `88` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `22` · LZ77 `0x11/12`: `48` · Huffman `0x13`: `9` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `104` ROM pointer tables (`≥32` entries, `10` `≥200`) · `36` relative `u32` TOCs · `628` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x16e1ba`, `0x208e44`, `0x20beb8`, `0x21e050`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
