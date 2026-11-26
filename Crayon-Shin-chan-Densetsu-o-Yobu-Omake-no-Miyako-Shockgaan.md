# Crayon Shin-chan - Densetsu o Yobu Omake no Miyako Shockgaan!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BC2J-r0-963735044019bd10.html)**

- **Full Release Title:** Crayon Shin-chan - Densetsu o Yobu Omake no Miyako Shockgaan! (Japan)
- **Game Code / Family:** `BC2J` / `BC2`
- **Release Key:** `BC2J-r0-963735044019bd10`
- **Engine / SDK Community:** `comm-021`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BC2J-r0-963735044019bd10-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080ec8e8)
- **Button Sequence:** `R, R, R, LEFT, RIGHT, START`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300294C` · **ROM Table Address:** `0x080ec8e8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BC2J
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BC2J_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BC2J_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `371` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V126`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 205,590 B (200.8 KiB) (0.61%) | 2,396 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 254 B (0.00%) | 1 |
| **Unknown** | 33,348,588 B (31.80 MiB) (99.39%) | 2,339 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 4,736 |
| **Coverage %** | **0.61%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,466 / 4,736 (52.07%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,388 · 152,256 B (148.7 KiB)) · `compress.bios-huffman` (6 · 38,686 B (37.8 KiB)) · `audio.m4a-song-table` (1 · 14,456 B (14.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x016D3B00` | 9,618,434 B (9.17 MiB) | `6.205` bits/B | 0 |
| `0x0080ADB4` | 6,640,428 B (6.33 MiB) | `6.426` bits/B | 0 |
| `0x003D7874` | 3,405,284 B (3.25 MiB) | `6.592` bits/B | 0 |
| `0x01130C30` | 2,758,412 B (2.63 MiB) | `6.466` bits/B | 0 |
| `0x013D287A` | 2,699,278 B (2.57 MiB) | `6.831` bits/B | 0 |

- **Download Asset Map:** [`BC2J-r0-963735044019bd10.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BC2J-r0-963735044019bd10.asset-map.json.gz) (273,033 B (266.6 KiB))

```sh
gzip -dk BC2J-r0-963735044019bd10.asset-map.json.gz && gbakit map verify rom.gba BC2J-r0-963735044019bd10.asset-map.json
gbakit assets export rom.gba --asset-map BC2J-r0-963735044019bd10.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`65` ASCII strings · `8` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `3` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `98` ROM pointer tables (`≥32` entries, `10` `≥200`) · `29` relative `u32` TOCs · `211` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x27df52`, `0x335ba2`, `0x3506ee`, `0x3664c8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
