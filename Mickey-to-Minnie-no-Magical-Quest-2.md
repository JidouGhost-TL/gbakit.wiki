# Mickey to Minnie no Magical Quest 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A29J-r0-b96b203aecf90146.html)**

- **Full Release Title:** Mickey to Minnie no Magical Quest 2 (Japan)
- **Game Code / Family:** `A29J` / `A29`
- **Release Key:** `A29J-r0-b96b203aecf90146`
- **Engine / SDK Community:** `comm-040`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A29J-r0-b96b203aecf90146-boot.png) ![Live VRAM Tiles](screenshots/A29J-r0-b96b203aecf90146-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0806eb1c)
- **Button Sequence:** `DOWN, A, B, SELECT, START, RIGHT, LEFT, UP, R, L`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000012` · **ROM Table Address:** `0x0806eb1c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A29J
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1071` non-zero tiles · `22` active palettes · VRAM ROM matches: `26/129` · PRAM ROM matches: `0/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 32,706 B (31.9 KiB) (0.78%) | 366 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 234,576 B (229.1 KiB) (5.59%) | 1 |
| **Unknown** | 3,927,022 B (3.75 MiB) (93.63%) | 340 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 707 |
| **Coverage %** | **6.37%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 377 / 707 (53.32%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (352 · 27,584 B (26.9 KiB)) · `studio.is-asc03` (12 · 2,658 B (2.6 KiB)) · `audio.m4a-song-table` (1 · 2,272 B (2.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000A0F34` | 553,556 B (540.6 KiB) | `7.030` bits/B | 0 |
| `0x00207F0C` | 274,376 B (267.9 KiB) | `6.621` bits/B | 0 |
| `0x00383CD0` | 229,964 B (224.6 KiB) | `6.811` bits/B | 0 |
| `0x001D1094` | 155,552 B (151.9 KiB) | `6.206` bits/B | 0 |
| `0x00291504` | 130,000 B (127.0 KiB) | `6.683` bits/B | 0 |

- **Download Asset Map:** [`A29J-r0-b96b203aecf90146.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A29J-r0-b96b203aecf90146.asset-map.json.gz) (46,045 B (45.0 KiB))

```sh
gzip -dk A29J-r0-b96b203aecf90146.asset-map.json.gz && gbakit map verify rom.gba A29J-r0-b96b203aecf90146.asset-map.json
gbakit assets export rom.gba --asset-map A29J-r0-b96b203aecf90146.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`14` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `5` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `33` ROM pointer tables (`≥32` entries, `4` `≥200`) · `1` relative `u32` TOCs · `133` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x008794`, `0x008918`, `0x008998` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x008910`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f815c`, `0x12c2be`, `0x20c172`, `0x2165fa`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
