# Legends of Wrestling II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2LE-r0-07ebf45c939725cb.html)** · **[Save Format Map](Legends-of-Wrestling-II-Save-map)**

- **Full Release Title:** Legends of Wrestling II (USA, Europe)
- **Game Code / Family:** `A2LE` / `A2L`
- **Release Key:** `A2LE-r0-07ebf45c939725cb`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A2LE-r0-07ebf45c939725cb-boot.png) ![Loaded](screenshots/A2LE-r0-07ebf45c939725cb-loaded.png) ![Live VRAM Tiles](screenshots/A2LE-r0-07ebf45c939725cb-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08034fd4)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, A, B, R, L, SELECT, START`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000027` · **ROM Table Address:** `0x08034fd4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A2LE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A2LE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A2LE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Legends of Wrestling II Save Map](Legends-of-Wrestling-II-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/legends-of-wrestling-ii/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `225` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `683` non-zero tiles · `32` active palettes · VRAM ROM matches: `0/83` · PRAM ROM matches: `1/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 360,944 B (352.5 KiB) (4.30%) | 284 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 16,960 B (16.6 KiB) (0.20%) | 1 |
| **Unknown** | 8,010,704 B (7.64 MiB) (95.50%) | 267 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 552 |
| **Coverage %** | **4.50%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 262 / 552 (47.46%) | — |

- **Top Identified Formats:** `audio.konami-sample` (28 · 284,548 B (277.9 KiB)) · `gfx.gba-palette` (254 · 60,928 B (59.5 KiB)) · `compress.bios-huffman` (1 · 15,276 B (14.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00247F40` | 777,152 B (758.9 KiB) | `7.651` bits/B | 0 |
| `0x004C8218` | 647,448 B (632.3 KiB) | `7.612` bits/B | 0 |
| `0x000FE614` | 367,532 B (358.9 KiB) | `7.648` bits/B | 0 |
| `0x00313C30` | 320,724 B (313.2 KiB) | `7.582` bits/B | 0 |
| `0x001DB394` | 293,996 B (287.1 KiB) | `7.679` bits/B | 0 |

- **Download Asset Map:** [`A2LE-r0-07ebf45c939725cb.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2LE-r0-07ebf45c939725cb.asset-map.json.gz) (37,071 B (36.2 KiB))

```sh
gzip -dk A2LE-r0-07ebf45c939725cb.asset-map.json.gz && gbakit map verify rom.gba A2LE-r0-07ebf45c939725cb.asset-map.json
gbakit assets export rom.gba --asset-map A2LE-r0-07ebf45c939725cb.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`334` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `5` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `0` `≥200`) · `2` relative `u32` TOCs · `119` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x5f61dc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x164632`, `0x37bde8`, `0x557dd0`, `0x5673b0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
