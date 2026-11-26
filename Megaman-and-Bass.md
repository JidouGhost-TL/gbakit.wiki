# Megaman & Bass

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A6ME-r0-bac48ba865906942.html)** · **[Save Format Map](Megaman-and-Bass-Save-map)**

- **Full Release Title:** Megaman & Bass (USA)
- **Game Code / Family:** `A6ME` / `A6M`
- **Release Key:** `A6ME-r0-bac48ba865906942`
- **Engine / SDK Community:** `comm-062`
- **Battery Save Media:** `EEPROM 64K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x084f20cc)
- **Button Sequence:** `B, START, DOWN, A, SELECT, START, DOWN, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03007E9D` · **ROM Table Address:** `0x084f20cc`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A6ME
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A6ME_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A6ME_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Megaman & Bass Save Map](Megaman-and-Bass-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-and-bass/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 280,626 B (274.0 KiB) (3.35%) | 1,141 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 634,380 B (619.5 KiB) (7.56%) | 1 |
| **Unknown** | 7,473,602 B (7.13 MiB) (89.09%) | 1,117 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,259 |
| **Coverage %** | **10.91%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,159 / 2,259 (51.31%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,135 · 202,400 B (197.7 KiB)) · `compress.bios-huffman` (4 · 74,962 B (73.2 KiB)) · `audio.m4a-song-table` (1 · 3,072 B (3.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004F0D20` | 2,573,524 B (2.45 MiB) | `6.400` bits/B | 0 |
| `0x00111054` | 849,900 B (830.0 KiB) | `6.123` bits/B | 0 |
| `0x002F0B28` | 348,760 B (340.6 KiB) | `6.257` bits/B | 0 |
| `0x004487C8` | 342,152 B (334.1 KiB) | `6.853` bits/B | 0 |
| `0x003BBB24` | 284,188 B (277.5 KiB) | `7.214` bits/B | 0 |

- **Download Asset Map:** [`A6ME-r0-bac48ba865906942.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A6ME-r0-bac48ba865906942.asset-map.json.gz) (103,573 B (101.1 KiB))

```sh
gzip -dk A6ME-r0-bac48ba865906942.asset-map.json.gz && gbakit map verify rom.gba A6ME-r0-bac48ba865906942.asset-map.json
gbakit assets export rom.gba --asset-map A6ME-r0-bac48ba865906942.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`326` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `8` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `63` ROM pointer tables (`≥32` entries, `4` `≥200`) · `0` relative `u32` TOCs · `216` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x162808`, `0x19cbc0`, `0x1a1504`, `0x1a5f7a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
