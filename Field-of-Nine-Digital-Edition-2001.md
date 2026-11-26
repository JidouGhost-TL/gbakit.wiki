# Field of Nine - Digital Edition 2001

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AF9J-r0-e1173825f63ace56.html)** · **[Save Format Map](Field-of-Nine-Digital-Edition-2001-Save-map)**

- **Full Release Title:** Field of Nine - Digital Edition 2001 (Japan)
- **Game Code / Family:** `AF9J` / `AF9`
- **Release Key:** `AF9J-r0-e1173825f63ace56`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AF9J-r0-e1173825f63ace56-boot.png) ![Loaded](screenshots/AF9J-r0-e1173825f63ace56-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0805585c)
- **Button Sequence:** `RIGHT, UP, START, UP, DOWN, UP`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030001DE` · **ROM Table Address:** `0x0805585c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AF9J
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AF9J_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AF9J_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Field of Nine - Digital Edition 2001 Save Map](Field-of-Nine-Digital-Edition-2001-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/field-of-nine-digital-edition-2001/field-of-nine-digital-edition-2001.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/field-of-nine-digital-edition-2001/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `29` · **Caller Chains:** `5` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 195,958 B (191.4 KiB) (2.34%) | 550 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,913,036 B (1.82 MiB) (22.81%) | 1 |
| **Unknown** | 6,279,614 B (5.99 MiB) (74.86%) | 500 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,051 |
| **Coverage %** | **25.14%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 592 / 1,051 (56.33%) | — |

- **Top Identified Formats:** `compress.bios-rle` (1 · 122,654 B (119.8 KiB)) · `gfx.gba-palette` (547 · 66,944 B (65.4 KiB)) · `audio.m4a-song-table` (1 · 6,168 B (6.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0008183C` | 352,408 B (344.1 KiB) | `6.468` bits/B | 0 |
| `0x00104B8C` | 342,184 B (334.2 KiB) | `6.561` bits/B | 0 |
| `0x001E2478` | 327,740 B (320.1 KiB) | `6.350` bits/B | 0 |
| `0x00158454` | 264,924 B (258.7 KiB) | `6.352` bits/B | 0 |
| `0x00254F70` | 261,588 B (255.5 KiB) | `6.585` bits/B | 0 |

- **Download Asset Map:** [`AF9J-r0-e1173825f63ace56.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AF9J-r0-e1173825f63ace56.asset-map.json.gz) (62,757 B (61.3 KiB))

```sh
gzip -dk AF9J-r0-e1173825f63ace56.asset-map.json.gz && gbakit map verify rom.gba AF9J-r0-e1173825f63ace56.asset-map.json
gbakit assets export rom.gba --asset-map AF9J-r0-e1173825f63ace56.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `5` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `1` `≥200`) · `52` relative `u32` TOCs · `261` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001b5c`, `0x001b88`, `0x00202c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002024`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d640c`, `0x107566`, `0x108bd0`, `0x1303c6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
