# Sengoku Kakumei Gaiden

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A7GJ-r0-ddacf5ccaeb9713c.html)**

- **Full Release Title:** Sengoku Kakumei Gaiden (Japan)
- **Game Code / Family:** `A7GJ` / `A7G`
- **Release Key:** `A7GJ-r0-ddacf5ccaeb9713c`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A7GJ-r0-ddacf5ccaeb9713c-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0804c390)
- **Button Sequence:** `START, RIGHT, LEFT, UP, START, START, RIGHT, LEFT, RIGHT, LEFT, LEFT, UP, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03001B30` · **ROM Table Address:** `0x0804c390`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A7GJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A7GJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A7GJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `422` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,200,884 B (1.15 MiB) (14.32%) | 1,180 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 683,656 B (667.6 KiB) (8.15%) | 1 |
| **Unknown** | 6,504,068 B (6.20 MiB) (77.53%) | 1,009 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,190 |
| **Coverage %** | **22.47%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,239 / 2,190 (56.58%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (564 · 1,081,518 B (1.03 MiB)) · `gfx.gba-palette` (613 · 113,216 B (110.6 KiB)) · `audio.m4a-song-table` (1 · 4,456 B (4.4 KiB)) · `compress.bios-huffman` (1 · 1,502 B (1.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004C1A60` | 785,288 B (766.9 KiB) | `7.222` bits/B | 0 |
| `0x004310BC` | 592,260 B (578.4 KiB) | `7.202` bits/B | 8 |
| `0x003D9E88` | 262,032 B (255.9 KiB) | `2.956` bits/B | 0 |
| `0x00151224` | 198,668 B (194.0 KiB) | `2.234` bits/B | 0 |
| `0x002CC090` | 182,684 B (178.4 KiB) | `1.363` bits/B | 0 |

- **Download Asset Map:** [`A7GJ-r0-ddacf5ccaeb9713c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A7GJ-r0-ddacf5ccaeb9713c.asset-map.json.gz) (106,359 B (103.9 KiB))

```sh
gzip -dk A7GJ-r0-ddacf5ccaeb9713c.asset-map.json.gz && gbakit map verify rom.gba A7GJ-r0-ddacf5ccaeb9713c.asset-map.json
gbakit assets export rom.gba --asset-map A7GJ-r0-ddacf5ccaeb9713c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`10` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `1` `≥200`) · `17` relative `u32` TOCs · `199` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003e94`, `0x003ea4`, `0x0481ec` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x04856c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4cc606`, `0x58868e`, `0x684fd2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
