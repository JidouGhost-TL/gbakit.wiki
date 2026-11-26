# Doraemon - Dokodemo Walker

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADPJ-r0-0b346b4e13f1f649.html)**

- **Full Release Title:** Doraemon - Dokodemo Walker (Japan)
- **Game Code / Family:** `ADPJ` / `ADP`
- **Release Key:** `ADPJ-r0-0b346b4e13f1f649`
- **Engine / SDK Community:** `comm-054`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/ADPJ-r0-0b346b4e13f1f649-boot.png) ![Live VRAM Tiles](screenshots/ADPJ-r0-0b346b4e13f1f649-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08051978)
- **Button Sequence:** `B, SELECT, START, RIGHT, A, B, SELECT, START, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000001` · **ROM Table Address:** `0x08051978`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ADPJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ADPJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ADPJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1217` non-zero tiles · `12` active palettes · VRAM ROM matches: `144/157` · PRAM ROM matches: `1/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 16,392 B (16.0 KiB) (0.20%) | 273 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,260,476 B (1.20 MiB) (15.03%) | 1 |
| **Unknown** | 7,111,740 B (6.78 MiB) (84.78%) | 262 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 536 |
| **Coverage %** | **15.22%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 287 / 536 (53.54%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (271 · 15,392 B (15.0 KiB)) · `audio.m4a-song-table` (1 · 808 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004501E8` | 1,836,664 B (1.75 MiB) | `4.878` bits/B | 0 |
| `0x00310B34` | 1,068,628 B (1.02 MiB) | `2.112` bits/B | 0 |
| `0x006128B8` | 760,716 B (742.9 KiB) | `3.731` bits/B | 0 |
| `0x000A4ABC` | 490,608 B (479.1 KiB) | `5.713` bits/B | 0 |
| `0x00261500` | 338,196 B (330.3 KiB) | `2.309` bits/B | 0 |

- **Download Asset Map:** [`ADPJ-r0-0b346b4e13f1f649.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ADPJ-r0-0b346b4e13f1f649.asset-map.json.gz) (32,317 B (31.6 KiB))

```sh
gzip -dk ADPJ-r0-0b346b4e13f1f649.asset-map.json.gz && gbakit map verify rom.gba ADPJ-r0-0b346b4e13f1f649.asset-map.json
gbakit assets export rom.gba --asset-map ADPJ-r0-0b346b4e13f1f649.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`6` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `19` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `1` `≥200`) · `9` relative `u32` TOCs · `214` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x029c94`, `0x029d10`, `0x029d3c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02a0a0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ab0a6`, `0x114fb4`, `0x115418`, `0x12a4ca`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
